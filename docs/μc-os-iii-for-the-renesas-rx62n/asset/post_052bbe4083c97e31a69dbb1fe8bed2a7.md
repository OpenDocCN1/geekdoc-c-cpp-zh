
### EXAMPLE

```
void CommTask(void *p_arg)
{
    OS_ERR      err;
    OS_SEM_CTR  ctr;
    CPU_TS      ts;

    (void)&p_arg;
    while (DEF_ON) {
        ;
        ctr = OSTaskSemPend(100,
                            OS_OPT_PEND_BLOCKING,
                            &ts,
                            &err);
        /* Check "err" */
        ;
    }
}
```

## A-70 OSTaskSemPendAbort()

```
CPU_BOOLEAN OSTaskSemPendAbort (OS_TCB *p_tcb,
                                OS_OPT opt,
                                OS_ERR *p_err)
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| OS_TASK.C | Task only | OS_CFG_TASK_SEM_PEND_ABORT_EN |

OSTaskSemPendAbort() aborts and readies a task currently waiting on its built-in semaphore. This function should be used to fault-abort the wait on the task's semaphore, rather than to normally signal the task via OSTaskSemPost().

### ARGUMENTS

- **p_tcb**: is a pointer to the task for which the pend must be aborted. Note that it does not make sense to pass a NULL pointer or the address of the calling task's TCB since, by definition, the calling task cannot be pending.
- **opt**: provides options for this function.
- **OS_OPT_POST_NONE**: no option specified, call the scheduler by default.
- **OS_OPT_POST_NO_SCHED**: specifies that the scheduler should not be called even if the pend of a higher-priority task has been aborted. Scheduling will need to occur from another function. Use this option if the task calling OSTaskSemPendAbort() will be doing additional pend aborts, rescheduling will not take place until finished, and multiple pend aborts are to take effect simultaneously.
- **p_err**: is a pointer to a variable that holds an error code:
    - **OS_ERR_NONE**: the pend was aborted for the specified task.
    - **OS_ERR_PEND_ABORT_ISR**: if called from an ISR
    - **OS_ERR_PEND_ABORT_NONE**: if the task was not waiting for a signal.
    - **OS_ERR_PEND_ABORT_SELF**: if p_tcb is a NULL pointer or the TCB of the calling task is specified. The user is attempting to pend abort the calling task, which makes no sense since, by definition, the calling task is not pending.

### RETURNED VALUE

OSTaskSemPendAbort() returns DEF_TRUE if the task was made ready to run by this function. DEF_FALSE indicates that the task was not pending, or an error occurred.

### NOTES/WARNINGS

None

### EXAMPLE

```
OS_TCB CommRxTaskTCB;

void CommTask (void *p_arg)
{
    OS_ERR err;
    CPU_BOOLEAN aborted;

    (void)p_arg;

    while (DEF_ON) {
        ;
        aborted = OSTaskSemPendAbort(&CommRxTaskTCB,
                                    OS_OPT_POST_NONE,
                                    &err);
        /* Check "err" */
        ;
        ;
    }
}
```

## A-71 OSTaskSemPost()

```
OS_SEM_CTR OSTaskSemPost (OS_TCB *p_tcb,
                             OS_OPT opt,
                             OS_ERR *p_err)
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| OS_TASK.C | Task or ISR | Always enabled |

OSTaskSemPost() sends a signal to a task through its local semaphore.

If the task receiving the signal is actually waiting for a signal to be received, it will be made ready to run and, if the receiving task has a higher priority than the task sending the signal, the higher-priority task resumes, and the task sending the signal is suspended; that is, a context switch occurs. Note that scheduling only occurs if opt is set to OS_OPT_POST_NONE, because the OS_OPT_POST_NO_SCHED option does not cause the scheduler to be called.

### ARGUMENTS

- **p_tcb**: is a pointer to the TCB of the task being signaled. A NULL pointer indicates that the user is sending a signal to itself.
- **opt**: provides options to the call.
- **OS_OPT_POST_NONE**: No option, by default the scheduler will be called.
- **OS_OPT_POST_NO_SCHED**: Do not call the scheduler after the post, therefore the caller is resumed. Use this option if the task (or ISR) calling OSTaskSemPost() will be doing additional posts, reschedule waits until all is done, and multiple posts are to take effect simultaneously.
- **p_err**: is a pointer to a variable that will contain an error code returned by this function.
- **OS_ERR_NONE**: if the call was successful and the signal was sent.
- **OS_ERR_SEM_OVF**: the post would have caused the semaphore counter to overflow.

### RETURNED VALUE

The current value of the task's signal counter, or 0 if called from an ISR and OS_CFG_ISR_POST_DEFERRED_EN is set to 1.

### NOTES/WARNINGS

None

### EXAMPLE

```
OS_TCB CommTaskXTCB;

void CommTaskRx (void *p_arg)
{
    OS_ERR err;
    OS_SEM_CTR ctr;

    (void)&p_arg;

    while (DEF_ON) {
        ctr = OSTaskSemPend((OS_TCB *)&CommTaskXTCB,
                            OS_OPT_PEND_NONE,
                            0,
                            &err);
        /* Check "err" */
    }
}
```

## A-72 OSTaskSemSet()

```
OS_SEM_CTR OSTaskSemSet (OS_TCB *p_tcb,
                         OS_SEM_CTR cnt,
                         OS_ERR *p_err)
```

| File | Called from | Code enabled by |
|---|---|---|
| OS_TASK.C | Task or ISR | Always Enabled |

OSTaskSemSet() allows the user to set the value of the task's signal counter. Set the signal counter of the calling task by passing a NULL pointer for p_tcb.

### ARGUMENTS

- **p_tcb**: is a pointer to the task's OS_TCB to clear the signal counter. A NULL pointer indicates that the user wants to clear the caller's signal counter.
- **cnt**: the desired value for the task semaphore counter.
- **p_err**: is a pointer to a variable that will contain an error code returned by this function.
- **OS_ERR_NONE**: if the call was successful and the signal counter was cleared.
- **OS_ERR_SET_ISR**: if calling this function from an ISR

### RETURNED VALUE

The value of the signal counter prior to setting it.

### NOTES/WARNINGS

None

### EXAMPLE

```
OS_TCB    TaskY;

void TaskX (void *p_arg)
{
    OS_ERR  err;

    while (DEF_ON) {
        ;
        OSTaskSemSet(&TaskY,
                     0,
                     &err);
        /* Check "err"  */
        ;
    }
}
```

## A-73 OSTaskStatHook()

```
void OSTaskStatHook (void);
```

| File | Called from | Code enabled by |
|---|---|---|
| os_cpu_c.c | OS_TaskStat() ONLY | OS_CFG_TASK_STAT_EN |

This function is called by OS_TaskStat().

OSTaskStatHook() is part of the CPU port code and **must** not be called by the application code. OSTaskStatHook() is actually used by the µC/OS-III port developer.

### ARGUMENTS

None

### RETURNED VALUE

None

### NOTES/WARNINGS

Do not call this function from the application.

### EXAMPLE

The code below calls an application-specific hook that the application programmer can define. The user can simply set the value of OS_AppStatTaskHookPtr to point to the desired hook function as shown in the example. The statistic task calls OSTaskStatHook() which in turns calls App_OS_StatTaskHook() through OS_AppStatTaskHookPtr.

```
```c
void  App_OS_StatTaskHook (void)          /* OS_APP_HOOKS.C    */
{
    /* Your code goes here! */
}

void  App_OS_SetAllHooks (void)          /* OS_APP_HOOKS.C    */
{
    CPU_SR_ALLOC();

    CPU_CRITICAL_ENTER();
    ;
    OS_AppStatTaskHookPtr = App_OS_StatTaskHook;
    ;
    CPU_CRITICAL_EXIT();
}

void  OSStatTaskHook (void)                /* OS_CPU_C.C        */
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppStatTaskHookPtr != (OS_APP_HOOK_VOID)0) {     /* Call application hook */
        (*OS_AppStatTaskHookPtr)();
    }
#endif
}
```
```

## A-74 OSTaskStkChk()

```
void OSTaskStkChk( OS_TCB *p_tcb,
                   CPU_STK_SIZE *p_free,
                   CPU_STK_SIZE *p_used,
                   OS_ERR *p_err)
```

| File | Called from | Code enabled by |
|---|---|---|
| OS_TASK.C | Task only | OS_CFG_TASK_STK_CHK_EN |

OSTaskStkChk() determines a task's stack statistics. Specifically, it computes the amount of free stack space, as well as the amount of stack space used by the specified task. This function requires that the task be created with the OS_TASK_OPT_STK_CHK and OS_TASK_OPT_STK_CLR options.

Stack sizing is accomplished by walking from the bottom of the stack and counting the number of 0 entries on the stack until a non-zero value is found. It is possible to not set the OS_TASK_OPT_STK_CLR when creating the task if the startup code clears all RAM, and tasks are not deleted (this reduces the execution time of OSTaskCreate()).

µC/OS-III's statistic task calls OSTaskStkChk() for each task created and stores the results in each task's OS_TCB so your application doesn't need to call this function if the statistic task is enabled.

### ARGUMENTS

- **p_tcb**: is a pointer to the TCB of the task where the stack is being checked. A NULL pointer indicates that the user is checking the calling task's stack.
- **p_free**: is a pointer to a variable of type CPU_STK_SIZE and will contain the number of free "bytes" on the stack of the task being inquired about.
- **p_used**: is a pointer to a variable of type CPU_STK_SIZE and will contain the number of used "bytes" on the stack of the task being inquired about.
- **p_err**: is a pointer to a variable that will contain an error code returned by this function.
