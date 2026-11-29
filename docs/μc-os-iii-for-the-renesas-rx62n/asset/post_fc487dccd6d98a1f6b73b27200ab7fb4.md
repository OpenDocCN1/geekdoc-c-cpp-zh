
## EXAMPLE

```
void Task( void *p_arg )
{
    OS_ERR  err;

    (void)&p_arg;
    while (DEF_ON) {
        ;

        OSSchedRoundRobin(&err);   /* Give up the CPU to the next task at same priority */
        /* Check "err" */
        ;
    }
}
```

## A-45 OSSchedUnlock()

```
void OSSchedUnlock(OS_ERR *p_err);
```

| File | Called from | Code enabled by |
|---|---|---|
| os_core.c | Task only | N/A |

OSSchedUnlock() re-enables task scheduling whenever it is paired with OSSchedLock().

### ARGUMENTS

- **p_err**: is a pointer to a variable that will contain an error code returned by this function.
- **OS_ERR_NONE**: the call is successful and the scheduler is no longer locked.
- **OS_ERR_OS_NOT_RUNNING**: if calling this function before calling OSStart().
- **OS_ERR_SCHED_LOCKED**: indicate that scheduler is still locked. This would indicate that scheduler lock has not fully unnested
- **OS_ERR_SCHED_NOT_LOCKED**: if the user did not call OSSchedLock().
- **OS_ERR_SCHED_UNLOCK_ISR**: attempt to unlock scheduler from ISR.

### RETURNED VALUE

None

### NOTES/WARNINGS

None

## EXAMPLE

```
void TaskX( void *p_arg )
{
    OS_ERR  err;


    (void)&p_arg;
    while (DEF_ON) {
        ;
        OSSchedLock(&err);    /* Prevent other tasks to run   */
        /* Check "err"        */
        ;
        /* Code protected from context switch */
        OSSchedUnlock(&err);  /* Enable other tasks to run    */
        /* Check "err"        */
        ;
    }
}
```

## A-46 OSSemCreate()

```
void OSSemCreate (OS_SEM
 *p_sem,
 CPU_CHAR *p_name,
 OS_SEM_CTR cnt,
 OS_ERR *p_err)
```

| File | Called from | Code enabled by |
|---|---|---|
| OS_SEM.c | Task or startup code | OS_CFG_SEM_EN |

OSSemCreate() initializes a semaphore. Semaphores are used when a task wants exclusive access to a resource, needs to synchronize its activities with an ISR or a task, or is waiting until an event occurs. Use a semaphore to signal the occurrence of an event to one or multiple tasks, and use mutexes to guard shared resources. However, technically, semaphores allow for both.

### ARGUMENTS

**p_sem**
is a pointer to the semaphore control block. It is assumed that storage for the semaphore will be allocated in the application. In other words, declare a “global” variable as follows, and pass a pointer to this variable to `OSSemCreate()`:

```
OS_SEM MySem;
```

**p_name**
is a pointer to an ASCII string used to assign a name to the semaphore. The name can be displayed by debuggers or µC/Probe.

**cnt**
specifies the initial value of the semaphore.

If the semaphore is used for resource sharing, set the initial value of the semaphore to the number of identical resources guarded by the semaphore. If there is only one resource, the value should be set to 1 (this is called a binary semaphore). For multiple resources, set the value to the number of resources (this is called a counting semaphore).

If using a semaphore as a signaling mechanism, set the initial value to 0.

**p_err**
is a pointer to a variable used to hold an error code:

- **OS_ERR_NONE**: if the call is successful and the semaphore has been created.
- **OS_ERR_CREATE_ISR**: if calling this function from an ISR.
- **OS_ERR_NAME**: if `p_name` is a NULL pointer.
- **OS_ERR_OBJ_CREATED**: if the semaphore is already created.
- **OS_ERR_OBJ_PTR_NULL**: if `p_sem` is a NULL pointer.
- **OS_ERR_OBJ_TYPE**: if `p_sem` has been initialized to a different object type.

### RETURNED VALUE

None

### NOTES/WARNINGS

Semaphores must be created before they are used.

### EXAMPLE

```
OS_SEM SwSem;

void main (void)
{
    OS_ERR err;

    ;
    OSInit(&err);    /* Initialize uC/OS-III   */
    ;
    ;
    OSSemCreate(&SwSem,
               "Switch Semaphore",
               0,
               &err);
    /* Check "err" */
    ;
    ;
    OSStart(&err);   /* Start Multitasking     */
}
```

## A-47 OSSemDel()

```
void OSSemDel( OS_SEM *p_sem,
OS_OPT opt,
OS_ERR *p_err)
```

| File | Called from | Code enabled by |
|---|---|---|
| os_sem.c | Task only | OS_CFG_SEM_EN and OS_CFG_SEM_DEL_EN |

OSSemDel() is used to delete a semaphore. This function should be used with care as multiple tasks may rely on the presence of the semaphore. Generally speaking, before deleting a semaphore, first delete all the tasks that access the semaphore. As a rule, it is highly recommended to not delete kernel objects at run time.

Deleting the semaphore will not de-allocate the object. In other words, storage for the variable will still remain at the same location unless the semaphore is allocated dynamically from the heap. The dynamic allocation of objects has its own set of problems. Specifically, it is not recommended for embedded systems to allocate (and de-allocate) objects from the heap given the high likelihood of fragmentation.

### ARGUMENTS

- p_sem is a pointer to the semaphore.

- opt specifies one of two options: OS_OPT_DEL_NO_PEND or OS_OPT_DEL_ALWAYS.

OS_OPT_DEL_NO_PEND specifies to delete the semaphore only if no task is waiting on the semaphore. Because no task is “currently” waiting on the semaphore does not mean that a task will not attempt to wait for the semaphore later. How would such a task handle the situation waiting for a semaphore that was deleted? The application code will have to deal with this eventuality.

OS_OPT_DEL_ALWAYS specifies deleting the semaphore, regardless of whether tasks are waiting on the semaphore or not. If there are tasks waiting on the semaphore, these tasks will be made ready to run and informed (through an appropriate error code) that the reason the task is readied is that the semaphore it was waiting on was deleted. The same reasoning applies with the other option, how will the tasks handle the fact that the semaphore they want to wait for is no longer available?

p_err is a pointer to a variable used to hold an error code. The error code may be one of the following:

| Error Code | Description |
|---|---|
| OS_ERR_NONE | if the call is successful and the semaphore has been deleted. |
| OS_ERR_DEL_ISR | if attempting to delete the semaphore from an ISR. |
| OS_ERR_OBJ_PTR_NULL | if p_sem is a NULL pointer. |
| OS_ERR_OBJ_TYPE | if p_sem is not pointing to a semaphore. |
| OS_ERR_OPT_INVALID | if one of the two options mentioned in the opt argument is not specified. |
| OS_ERR_TASK_WAITING | if one or more tasks are waiting on the semaphore. |

### RETURNED VALUE

None

### NOTES/WARNINGS

Use this call with care because other tasks might expect the presence of the semaphore.

## EXAMPLE

```
OS_SEM SwSem;

void Task (void *p_arg)
{
    OS_ERR  err;

    (void)&p_arg;

    while (DEF_ON) {
        ;
        OSSemPend(&SwSem,
                  OS_OPT_PEND_ALWAYS,
                  0,
                  &err);
        /* Check "err" */
        ;
    }
}
```

## A-48 OSSemPend()

```
OS_SEM_CTR OSSemPend (OS_SEM *p_sem,
OS_TICK timeout,
OS_OPT opt,
CPU_TS *p_ts,
OS_ERR *p_err)
```

| File | Called from | Code enabled by |
|---|---|---|
| os_sem.c | Task only | OS_CFG_SEM_EN |

OSSemPend() is used when a task wants exclusive access to a resource, needs to synchronize its activities with an ISR or task, or is waiting until an event occurs.

When the semaphore is used for resource sharing, if a task calls OSSemPend() and the value of the semaphore is greater than 0, OSSemPend() decrements the semaphore and returns to its caller. However, if the value of the semaphore is 0, OSSemPend() places the calling task in the waiting list for the semaphore. The task waits until the owner of the semaphore (which is always a task in this case) releases the semaphore by calling OSSemPost(), or the specified timeout expires. If the semaphore is signaled before the timeout expires, µC/OS-III resumes the highest-priority task waiting for the semaphore.

When the semaphore is used as a signaling mechanism, the calling task waits until a task or an ISR signals the semaphore by calling OSSemPost(), or the specified timeout expires. If the semaphore is signaled before the timeout expires, µC/OS-III resumes the highest-priority task waiting for the semaphore.

A pended task that has been suspended with OSTaskSuspend() can obtain the semaphore. However, the task remains suspended until it is resumed by calling OSTaskResume().

OSSemPend() also returns if the pend is aborted or, the semaphore is deleted.

### ARGUMENTS

p_sem is a pointer to the semaphore.
