# OSSemQuery()

INT8U OSSemQuery(OS_EVENT *pevent, OS_SEM_DATA *pdata);

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 7 | OS_SEM.C | Task or ISR | OS_SEM_EN && OS_SEM_QUERY_EN |

OSSemQuery() obtains information about a semaphore. Your application must allocate an OS_SEM_DATA data structure used to receive data from the event control block of the semaphore. OSSemQuery() allows you to determine whether any tasks are waiting on the semaphore and how many tasks are waiting (by counting the number of 1s in the .OSEventTbl[] field) and obtains the semaphore count. Note that the size of .OSEventTbl[] is established by the #define constant OS_EVENT_TBL_SIZE (see uCOS_II.H).

# Arguments

+   pevent is a pointer to the semaphore. This pointer is returned to your application when the semaphore is created [see OSSemCreate()].

+   pdata is a pointer to a data structure of type OS_SEM_DATA, which contains the following fields

```
INT16U OSCnt;
INT8U OSEventTbl[OS_EVENT_TBL_SIZE];
INT8U OSEventGrp;
```

# Returned Value

OSSemQuery() returns one of these error codes:

+   OS_NO_ERR if the call is successful.
+   OS_ERR_EVENT_TYPE if you don't pass a pointer to a semaphore.
+   OS_ERR_PEVENT_NULL if pevent is a NULL pointer.

# Notes/Warnings

+   1. Semaphores must be created before they are used.