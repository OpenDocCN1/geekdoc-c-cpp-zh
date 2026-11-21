# Listing 7.1 Creating a semaphore. (Continued)

```
OS_EXIT_CRITICAL();
if (pevent != (OS_EVENT *)0) {             (6)
    pevent->>OSEventType = OS_EVENT_TYPE_SEM;   (7)
    pevent->>OSEventCnt = cnt;                  (8)
    pevent->>OSEventPtr = (void *)0;            (9)
    OS_EventWaitListInit(pevent);               (10)
}
return (pevent);             (11)
}
```

+   L7.1(1) A local variable called cpu_sr to support OS_CRITICAL_METHOD #3 is allocated.

+   L7.1(2) OSSemCreate() starts by making sure you are not calling this function from an ISR because this is not allowed. All kernel objects need to be created from task-level code or before multitasking starts.

+   L7.1(3) OSSemCreate() then attempts to obtain an ECB from the free list of ECBs (see Figure 6.5, page 160).

+   L7.1(5) The linked list of free ECBs is adjusted to point to the next free ECB.

+   L7.1(7) If an ECB is available, the ECB type is set to OS_EVENT_TYPE_SEM. Other OSSem????() function calls check this structure member to make sure that the ECB is of the proper type (i.e., a semaphore). This prevents you from calling OSSemPost() on an ECB that was created for use as a message mailbox (see Chapter 10, “Message Mailbox Management”).

+   L7.1(8) Next, the desired initial count for the semaphore is stored in the ECB.

+   L7.1(9) The .OSEventPtr field is then initialized to point to NULL because it doesn't belong to the free ECB linked list anymore.

+   L7.1(10) The wait list is then initialized by calling OS_EventWaitListInit() [see Section 6.04, “Initializing an ECB, OS_EventWaitListInit()”]. Because the semaphore is being initialized, there are no tasks waiting for it and thus, OS_EventWaitListInit() clears .OSEventGrp and .OSEventTbl[].

+   L7.1(11) Finally, OSSemCreate() returns a pointer to the ECB. This pointer must be used in subsequent calls to manipulate semaphores OSSemAccept(), OSSemDel(), OSSemPend(), OSSemPost() and OSSemQuery(). The pointer is basically used as the semaphore's handle. If no more ECBs exist, OSSemCreate() returns a NULL pointer. You should make it a habit to check the return values to ensure that you are getting the desired results. Passing NULL pointers to µC/OS-II does not make it fail because µC/OS-II validates arguments (only if OS_ARG_CHK_EN is set to 1, though).

Figure 7.2 shows the content of the ECB just before OSSemCreate() returns.