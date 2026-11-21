
### Notes/Warnings

- 1. Mutexes must be created before they are used.
- 2. You should **not** suspend the task that owns the mutex, have the mutex owner wait on any other µC/OS-II objects (i.e., semaphore, mailbox, or queue), and delay the task that owns the mutex. In other words, your code should hurry up and release the resource as quickly as possible.

### Example

```
OS_EVENT *DispMutex;

void DispTask (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        .
        OSMutexPend(DispMutex, 0, &err);       /* The only way this task continues is if ... */
        .                                       /* ... the mutex is available or signaled!    */
        .
    }
}
```

## OSMutexPost()

```
INT8U OSMutexPost(OS_EVENT *pevent);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 8 | OS_MUTEX.C | Task | OS_MUTEX_EN |

A mutex is signaled (i.e., released) by calling OSMutexPost(). You call this function only if you acquire the mutex by first calling either OSMutexAccept() or OSMutexPend(). If the priority of the task that owns the mutex has been raised when a higher priority task attempts to acquire the mutex, the original task priority of the task is restored. If one or more tasks are waiting for the mutex, the mutex is given to the highest priority task waiting on the mutex. The scheduler is then called to determine if the awakened task is now the highest priority task ready to run, and if so, a context switch is done to run the readied task. If no task is waiting for the mutex, the mutex value is simply set to available (0xFF).

### Arguments

- *pevent*: is a pointer to the mutex. This pointer is returned to your application when the mutex is created [see OSMutexCreate()].

### Returned Value

OSMutexPost() returns one of these error codes:

- *OS_NO_ERR*: if the call is successful and the mutex is released.
- *OS_ERR_EVENT_TYPE*: if you don't pass a pointer to a mutex to OSMutexPost().
- *OS_ERR_PEVENT_NULL*: if pevent is a NULL pointer.
- *OS_ERR_POST_ISR*: if you attempt to call OSMutexPost() from an ISR.
- *OS_ERR_NOT_MUTEX_OWNER*: if the task posting (i.e., signaling the mutex) doesn't actually own the mutex.

### Notes/Warnings

- 1. Mutexes must be created before they are used.
- 2. You cannot call this function from an ISR.

### Example

```
OS_EVENT *DispMutex;

void TaskX (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSMutexPost(DispMutex);
        switch (err) {
            case OS_NO_ERR: /* Mutex signaled */
            .
            .
            break;

            case OS_ERR_EVENT_TYPE:
            .
            .
            break;

            case OS_ERR_PEVENT_NULL:
            .
            .
            break;

            case OS_ERR_POST_ISR:
            .
            .
            break;
        }
        .
        .
    }
}
```

## OSMutexQuery()

```
INT8U OSMutexQuery(OS_EVENT *pevent, OS_MUTEX_DATA *pdata);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 8 | OS_MUTEX.C | Task | OS_MUTEX_EN && OS_MUTEX_QUERY_EN |

OSMutexQuery() is used to obtain run-time information about a mutex. Your application must allocate an OS_MUTEX_DATA data structure that is used to receive data from the event control block of the mutex. OSMutexQuery() allows you to determine whether any task is waiting on the mutex, how many tasks are waiting (by counting the number of 1s) in the .OSEventTbl[] field, obtain the PIP, and determine whether the mutex is available (1) or not (0). Note that the size of .OSEventTbl[] is established by the #define constant OS_EVENT_TBL_SIZE (see uCOS_II.H).

### Arguments

- **pevent**: is a pointer to the mutex. This pointer is returned to your application when the mutex is created [see OSMutexCreate()].

- **pdata**: is a pointer to a data structure of type OS_MUTEX_DATA, which contains the following fields

```
INT8U OSMutexPIP; /* The PIP of the mutex */
INT8U OSOwnerPrio; /* The priority of the mutex owner */
INT8U OSValue; /* The current mutex value, 1 means available, */
/* 0 means unavailable */
INT8U OSEventGrp; /* Copy of the mutex wait list */
INT8U OSEventTbl[OS_EVENT_TBL_SIZE];
```

### Returned Value

OSMutexQuery() returns one of these error codes:

- **OS_NO_ERR**: if the call is successful.
- **OS_ERR_EVENT_TYPE**: if you don't pass a pointer to a mutex to OSMutexQuery().
- **OS_ERR_PEVENT_NULL**: if pevent is a NULL pointer.
- **OS_ERR_QUERY_ISR**: if you attempt to call OSMutexQuery() from an ISR.

### Notes/Warnings

- 1. Mutexes must be created before they are used.
- 2. You cannot call this function from an ISR.

### Example

In this example, we check the contents of the mutex to determine the highest priority task that is waiting for it.

```
OS_EVENT *DispMutex;

void Task (void *pdata)
{
    OS_MUTEX_DATA mutex_data;
    INT8U   err;
    INT8U   highest;        /* Highest priority task waiting on mutex */
    INT8U   x;
    INT8U   y;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSMutexQuery(DispMutex, &mutex_data);
        if (err == OS_NO_ERR) {
            if (mutex_data.OSEventGrp != 0x00) {
                y       = OSUnMapTbl[mutex_data.OSEventGrp];
                x       = OSUnMapTbl[mutex_data.OSEventTbl[y]];
                highest = (y << 3) + x;
                .
                .
            }
        }
        .
        .
    }
}
```

## OSQAccept()

```
void *OSQAccept(OS_EVENT *pevent);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 11 | OS_Q.C | Task or ISR | OS_Q_EN |

OSQAccept() checks to see if a message is available in the desired message queue. Unlike OSQPend(), OSQAccept() does not suspend the calling task if a message is not available. In other words, OSQAccept() is non-blocking. If a message is available, it is extracted from the queue and returned to your application. This call is typically used by ISRs because an ISR is not allowed to wait for messages at a queue.

### Arguments

pevent is a pointer to the message queue from which the message is received. This pointer is returned to your application when the message queue is created [see OSQCreate()].

### Returned Value

A pointer to the message if one is available; NULL if the message queue does not contain a message.

### Notes/Warnings

- 1. Message queues must be created before they are used.

### Example

```
OS_EVENT *CommQ;

void Task (void *pdata)
{
    void *msg;

    pdata = pdata;
    for (;;) {
        msg = OSQAccept(CommQ);    /* Check queue for a message */
        if (msg != (void *)0) {    /* Message received, process */
            .
            .
        } else {
            /* Message not received, do .. */
            /* ... something else */
            .
            .
        }
    }
}
```

## OSQCreate()

```
OS_EVENT *OSQCreate(void **start, INT8U size);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 11 | OS_Q.C | Task or startup code | OS_Q_EN |

OSQCreate() creates a message queue. A message queue allows tasks or ISRs to send pointer-sized variables (messages) to one or more tasks. The meaning of the messages sent are application specific.

### Arguments

start is the base address of the message storage area. A message storage area is declared as an array of pointers to voids.
size is the size (in number of entries) of the message storage area.

### Returned Value

OSQCreate() returns a pointer to the event control block allocated to the queue. If no event control block is available, OSQCreate() returns a NULL pointer.

### Notes/Warnings

- 1. Queues must be created before they are used.

### Example

```
OS_EVENT *CommQ;
void       *CommMsg[10];

void main (void)
{
    OSInit();                    /* Initialize µC/OS-II         */
    .
    .
    CommQ = OSQCreate(&CommMsg[0], 10);   /* Create COMM Q   */
    .
    .
    OSStart();                   /* Start Multitasking          */
}
```
