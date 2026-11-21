
### Figure 11.4 A message queue as a circular buffer of pointers.

![](img/48effe1f78ef38c2e815fdb3029fd137_280_0.png)

- F11.4(3) Each entry contains a pointer. The pointer to the next message is deposited at the entry to which .OSQIn points, unless the queue is full (i.e., .OSQEntries == .OSQSize). Depositing the pointer at .OSQIn implements a First-In-First-Out (FIFO) queue, which is what OSQPost() does.

- F11.4(2) µC/OS-II implements a Last-In-First-Out (LIFO) queue by pointing to the entry preceding .OSQOut and depositing the pointer at that location [see OSQPostFront() and OSQPostOpt()].

- F11.4(4) The pointer is also considered full when .OSQEntries == .OSQSize. Message pointers are always extracted from the entry to which .OSQOut points.

- F11.4(5) The pointers .OSQStart and .OSQEnd are simply markers used to establish the beginning and end of the array so that .OSQIn and .OSQOut can wrap around to implement this circular motion.

## 11.00 Creating a Message Queue, OSQCreate()

A message queue (or simply a queue) needs to be created before it can be used. Creating a queue is accomplished by calling OSQCreate() and passing it two arguments: a pointer to an array that holds the messages and the size of this array. The array must be declared as an array of pointers to void, as follows

```
void *MyArrayOfMsg[SIZE];
```

You would pass the address of MyArrayOfMsg[] to OSQCreate(), as well as the size of this array. The message queue is assumed to be initially empty — it doesn’t contain any messages.

The code to create a queue is shown in Listing 11.1.

### Listing 11.1 Creating a message queue.

```
OS_EVENT *OSQCreate (void **start, INT16U size)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_EVENT  *pevent;
    OS_Q      *pq;

    if (OSIntNesting > 0) {
        return ((OS_EVENT *)0);
    }

    OS_ENTER_CRITICAL();
    pevent = OSEventFreeList;
    if (OSEventFreeList != (OS_EVENT *)0) {
        OSEventFreeList = (OS_EVENT *)OSEventFreeList->OSEventPtr;
    }
    OS_EXIT_CRITICAL();
    if (pevent != (OS_EVENT *)0) {
        OS_ENTER_CRITICAL();
        pq = OSQFreeList;
        if (pq != (OS_Q *)0) {
            OSQFreeList       = OSQFreeList->OSQPtr;
            OS_EXIT_CRITICAL();
            pq->OSQStart      = start;
            pq->OSQEnd        = &start[size];
            pq->OSQIn         = start;
            pq->OSQOut        = start;
            pq->OSQSize       = size;
            pq->OSQEntries    = 0;
            pevent->OSEventType = OS_EVENT_TYPE_Q;
            pevent->OSEventCnt  = 0;
            pevent->OSEventPtr  = pq;
            OSEventWaitListInit(pevent);
        } else {
            pevent->OSEventPtr = (void *)OSEventFreeList;
            OSEventFreeList    = pevent;
            OS_EXIT_CRITICAL();
        }
    }
}
```

- L11.1(1) A local variable called cpu_sr to support OS_CRITICAL_METHOD == 3 is allocated.

- L11.1(2) OSQCreate() starts by making sure you are not calling this function from an ISR because that's not allowed. All kernel objects need to be created from task-level code or before multitasking starts.

- L11.1(3) OSQCreate() then attempts to obtain an ECB from the free list of ECBs (see Figure 6.5) and adjusts the linked list accordingly.

- L11.1(4) If an ECB is available, OSQCreate() attempts to allocate a queue control block (OS_Q) from the free list of queue control blocks (refer to Figure 11.3) and adjusts the linked list accordingly.

- L11.1(5)

- L11.1(6) If a queue control block is available from the free list, the fields of the queue control block are initialized, followed by the ones of the ECB. You should note that the .OSEventType field is set to OS_EVENT_TYPE_Q so that subsequent message-queue services can check the validity of the ECB.

- L11.1(7) The wait list is cleared, indicating that no task is currently waiting on the message queue.

- L11.1(8) If an ECB is available but a queue control block is not, then the ECB is returned to the free list because we cannot satisfy the request to create a queue unless we also have a queue control block.

- L11.1(9) OSQCreate() returns either a pointer to the ECB upon successfully creating a message queue or a NULL pointer if not. This pointer must be used (if not NULL) in subsequent calls that operate on message queues. The pointer is used as the queue's handle.

### Listing 11.1 Creating a message queue. (Continued)

```
pevent = (OS_EVENT *)0;
}
}
return (pevent);           (9)
}
```

- L11.1(6) If a queue control block is available from the free list, the fields of the queue control block are initialized, followed by the ones of the ECB. You should note that the .OSEventType field is set to OS_EVENT_TYPE_Q so that subsequent message-queue services can check the validity of the ECB.

- L11.1(7) The wait list is cleared, indicating that no task is currently waiting on the message queue.

- L11.1(8) If an ECB is available but a queue control block is not, then the ECB is returned to the free list because we cannot satisfy the request to create a queue unless we also have a queue control block.

- L11.1(9) OSQCreate() returns either a pointer to the ECB upon successfully creating a message queue or a NULL pointer if not. This pointer must be used (if not NULL) in subsequent calls that operate on message queues. The pointer is used as the queue's handle.

## 11.01 Deleting a Message Queue, OSQDel()

The code to delete a message queue is shown in Listing 11.2, and this code is only generated by the compiler if OS_Q_DEL_EN is set to 1 in OS_CFG.H. You must use this function with caution because multiple tasks could attempt to access a deleted message queue. Generally speaking, before you delete a message queue, you first delete all the tasks that can access the message queue.

### Listing 11.2 Deleting a message queue.

```
OS_EVENT *OSQDel (OS_EVENT *pevent, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
```

### Listing 11.2 Deleting a message queue. (Continued)

```
#endif
BOOLEAN tasks_waiting;
OS_Q *pq;

if (OSIntNesting > 0) {
    *err = OS_ERR_DEL_ISR;
    return ((OS_EVENT *)0);
}

#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {
    *err = OS_ERR_PEVENT_NULL;
    return (pevent);
}

if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
    *err = OS_ERR_EVENT_TYPE;
    return (pevent);
}

#endif
OS_ENTER_CRITICAL();
if (pevent->OSEventGrp != 0x00) {
    tasks_waiting = TRUE;
} else {
    tasks_waiting = FALSE;
}

switch (opt) {
    case OS_DEL_NO_PEND:
        if (tasks_waiting == FALSE) {
            pq = pevent->OSEventPtr;
            pq->OSQPtr = OSQFreeList;
            OSQFreeList = pq;
            pevent->OSEventType = OS_EVENT_TYPE_UNUSED;
            pevent->OSEventPtr = OSEventFreeList;
            OSEventFreeList = pevent;
            OS_EXIT_CRITICAL();
            *err = OS_NO_ERR;
            return ((OS_EVENT *)0);
        }
}
```

### Listing 11.2 Deleting a message queue. (Continued)

```
} else {
    OS_EXIT_CRITICAL();
    *err = OS_ERR_TASK_WAITING;
    return (pevent);
}

case OS_DEL_ALWAYS:
    while (pevent->OSEventGrp != 0x00) {      (9)
        OS_EventTaskRdy(pevent, (void *)0, OS_STAT_0);   (10)
    }
    pq             = pevent->OSEventPtr;       (11)
    pq->OSQptr     = OSQFreeList;
    OSQFreeList    = pq;
    pevent->OSEventType = OS_EVENT_TYPE_UNUSED;   (12)
    pevent->OSEventPtr  = OSEventFreeList;        (13)
    OSEventFreeList     = pevent;
    OS_EXIT_CRITICAL();
    if (tasks_waiting == TRUE) {
        OS_Sched();                              (14)
    }
    *err = OS_NO_ERR;
    return ((OS_EVENT *)0);                      (15)

default:
    OS_EXIT_CRITICAL();
    *err = OS_ERR_INVALID_OPT;
    return (pevent);
}
}
```

- L11.2(1) OSQDel() starts by making sure that this function is not called from an ISR because that's not allowed.

- L11.2(2)

- L11.2(3) If OS_ARG_CHK_EN (see OS_CFG.H) is set to 1, OSQDel() validates pevent to ensure that it's not a NULL pointer and that it points to an ECB that was created as a queue.

- L11.2(4) OSQDel() then determines whether any tasks are waiting on the queue. The flag tasks_waiting is set accordingly.

Based on the option (i.e., opt) specified in the call, OSQDel() either deletes the queue only if no tasks are pending on the queue (opt == OS_DEL_NO_PEND) or deletes the queue even if tasks are waiting (opt == OS_DEL_ALWAYS).

- L11.2(5) When opt is set to OS_DEL_NO_PEND and no task is waiting on the queue, OSQDel() starts by returning the queue control block to the free list.

- L11.2(7) OSQDel() then marks the ECB as unused, and the ECB is returned to the free list of ECBs. This process allows another message queue (or any other ECB-based object) to be created.

- L11.2(8) You should note that OSQDel() returns a NULL pointer because, at this point, the queue should no longer be accessed through the original pointer. You should call OSQDel() as follows QPtr = OSQDel(QPtr, opt, &err); OSQDel() returns an error code if any tasks are waiting on the queue (i.e., OS_ERR_TASK_WAITING) because by specifying OS_DEL_NO_PEND you indicated that you didn't want to delete the queue if tasks are waiting on the queue.

- L11.2(10) When opt is set to OS_DEL_ALWAYS, then all tasks waiting on the queue are readied. Each task thinks it received a message when in fact no message has been sent. The task should examine the pointer returned to it to make sure it's non-NULL. Also, you should note that interrupts are disabled while each task is being readied. This feature, of course, increases the interrupt latency of your system.

- L11.2(11) OSQDel() then returns the queue control block to the free list.

- L11.2(13) After all pending tasks are readied, OSQDel() marks the ECB as unused, and the ECB is returned to the free list of ECBs.

- L11.2(14) The scheduler is called only if tasks were waiting on the queue.

- L11.2(15) Again, you should note that OSQDel() returns a NULL pointer because, at this point, the queue should no longer be accessed through the original pointer.

## 11.02 Waiting for a Message at a Queue (Blocking), OSQPend()

The code to wait for a message to arrive at a queue is shown in Listing 11.3.

### Listing 11.3 Waiting for a message to arrive at a queue.

```
void  *OSQPend (OS_EVENT *pevent, INT16U timeout, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    void      *msg;
    OS_Q      *pq;
```
