
## A-17 OSFlagPendGetFlagsRdy()

```c
OS_FLAGS OSFlagPendGetFlagsRdy (OS_ERR *p_err)
```

| File | Called from | Code enabled by |
|---|---|---|
| OS_FLAG.C | Task only | OS_CFG_FLAG_EN |

OSFlagPendGetFlagsRdy() is used to obtain the flags that caused the current task to be ready to run. This function allows the user to know “Who done it”

### ARGUMENTS

- OS_ERR_NONE: No error.
- OS_ERR_PEND_ISR: When attempting to call this function from an ISR.

### RETURNED VALUE

The value of the flags that caused the current task to become ready to run.

### NOTES/WARNINGS

The event flag group must be created before it is used.

### EXAMPLE

```c
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP EngineStatus;

void Task (void *p_arg)
{
    OS_ERR err;
    OS_FLAGS value;
    OS_FLAGS flags_rdy;

    (void)&p_arg;

    while (DEF_ON) {
        value = OSFlagPend(&EngineStatus,
                           ENGINE_OIL_PRES_OK + ENGINE_OIL_TEMP_OK,
                           OS_FLAG_WAIT_SET_ALL + OS_FLAG_CONSUME,
                           0,
                          &err);

        /* Check "err" */
        flags_rdy = OSFlagPendGetFlagsRdy(&err);
        /* Check "err" */
        :
    }
}
```

## A-18 OSFlagPost()

```c
OS_FLAGS OSFlagPost (OS_FLAG_GRP *p_grp,
OS_FLAGS flags,
OS_OPT opt,
OS_ERR *p_err)
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| OS_FLAG.C | Task or ISR | OS_CFG_FLAG_EN |

Set or clear event flag bits by calling OSFlagPost(). The bits to be cleared are specified in a bit mask (i.e., the flags argument). OSFlagPost() readies each task that has its desired bits satisfied by this call. The user can set or clear bits that are already set or cleared.

### ARGUMENTS

- **p_grp** is a pointer to the event flag group.
- **flags** specifies which bits to be set or cleared. If opt is OS_OPT_POST_FLAG_SET, each bit that is set in flags will set the corresponding bit in the event flag group. For example to set bits 0, 4, and 5, set flags to 0x31 (note that bit 0 is the least significant bit). If opt is OS_OPT_POST_FLAG_CLR, each bit that is set in flags will clear the corresponding bit in the event flag group. For example to clear bits 0, 4, and 5, specify flags as 0x31 (again, bit 0 is the least significant bit).
- **opt** indicates whether the flags are set (OS_OPT_POST_FLAG_SET) or cleared (OS_OPT_POST_FLAG_CLR).
- The user may also “add” OS_OPT_POST_NO_SCHED so that µC/OS-III will not call the scheduler after the post.
- **p_err** is a pointer to an error code and can be:
  - OS_ERR_NONE: the call is successful.
  - OS_ERR_FLAG_INVALID_OPT: specify an invalid option.
  - OS_ERR_OBJ_PTR_NULL: the user passed a NULL pointer.
  - OS_ERR_OBJ_TYPE: the user is not pointing to an event flag group.

### RETURNED VALUE

The new value of the event flags.

### NOTES/WARNINGS

- 1. Event flag groups must be created before they are used.
- 2. The execution time of this function depends on the number of tasks waiting on the event flag group. However, the execution time is still deterministic.
- 3. Although the example below shows that we are posting from a task, OSFlagPost() can also be called from an ISR.

### EXAMPLE

```c
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP EngineStatusFlags;

void TaskX (void *p_arg)
{
    OS_ERR err;
    OS_FLAGS flags;

    (void)&p_arg;

    while (DEF_ON) {
        ;
        flags = OSFlagPost(&EngineStatusFlags,
                           ENGINE_START,
                           OS_OPT_POST_FLAG_SET,
                           &err);
        /* Check "err" */
        ;
        ;
    }
}
```

## A-19 OSIdleTaskHook()

```c
void OSIdleTaskHook (void);
```

| File | Called from | Code enabled by |
|---|---|---|
| os_cpu_c.c | OS_IdleTask() ONLY | N/A |

This function is called by OS_IdleTask().

OSIdleTaskHook() is part of the CPU port code and this function must not be called by the application code. OSIdleTaskHook() is used by the µC/OS-III port developer.

OSIdleTaskHook() runs in the context of the idle task so that it is important to make sure there is sufficient stack space in the idle task. OSIdleTaskHook() must not make any OS???Pend() calls, call OSTaskSuspend() or OSTimeDly???(). In other words, this function must never be allowed to make a blocking call.

### ARGUMENTS

None

### RETURNED VALUE

None

### NOTES/WARNINGS

- Never make blocking calls from OSIdleTaskHook().
- Do not call this function from your application.

### EXAMPLE

The code below calls an application-specific hook that the application programmer can define. The user can simply set the value of OS_AppIdleTaskHookPtr to point to the desired hook function which in this case assumes defined in OS_APP_HOOKS.C. The idle task calls OSIdleTaskHook() which in turns calls App_OS_IdleTaskHook() through OS_AppIdleTaskHookPtr.

This feature is very useful when there is a processor that can enter low-power mode. When µC/OS-III has no other task to run, the processor can be put to sleep waiting for an interrupt to wake it up.

```c
void App_OS_IdleTaskHook (void)                                        /* See OS_APP_HOOKS.C   */
{
    /* Your code goes here! */
    /* Put the CPU in low power mode (optional) */
}

void App_OS_SetAllHooks (void)                                         /* OS_APP_HOOKS.C       */
{
    CPU_SR_ALLOC();

    CPU_CRITICAL_ENTER();
    :
    OS_AppIdleTaskHookPtr = App_OS_IdleTaskHook;
    :
    CPU_CRITICAL_EXIT();
}

void OSIdleTaskHook (void)                                             /* See OS_CPU_C.C       */
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppIdleTaskHookPtr != (OS_APP_HOOK_VOID)0) {   /* Call application hook */
        (OS_AppIdleTaskHookPtr)();
    }
#endif
}
```

## A-20 OSInit()

```c
void OSInit (OS_ERR *p_err);
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| os_core.c | Startup code only | N/A |

OSInit() initializes µC/OS-III and it must be called prior to calling any other µC/OS-III function. Including OSStart() (which will start multitasking).

### ARGUMENTS

p_err is a pointer to an error code and can be:

- OS_ERR_NONE initialization was successful.
- OS_ERR_??? some other OS_ERR_??? value returned by a sub-function of OSInit().

### RETURNED VALUES

None

### NOTES/WARNINGS

- OSInit() must be called before OSStart().
- OSInit() returns as soon as it detects an error in any of the sub-functions it calls. For example, if OSInit() encounters a problem initializing the task manager, an appropriate error code will be returned and OSInit() will not go any further. It is therefore important that the user checks the error code before starting multitasking.

### EXAMPLE

```c
void main (void)
{
    OS_ERR  err;

    OSInit(&err);                   /* Initialize uC/OS-III    */
    /* Check "err"                 */
    :

    OSStart(&err);                  /* Start Multitasking        */
    /* Check "err"                 */
    /* Code not supposed to end up here! */
}
```

## A-21 OSInitHook()

```c
void OSInitHook (void);
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| os_cpu_c.c | OSInit() | Always enabled |

OSInitHook() is a function that is called by µC/OS-III’s initialization code. OSInitHook() is typically implemented by the port implementer for the processor used. This hook allows the port to be extended to do such tasks as setup exception stacks, floating-point registers, and more. OSInitHook() is called at the beginning of OSInit(), before any µC/OS-III task and data structure have been initialized.

### ARGUMENTS

None

### RETURNED VALUES

None

### NOTES/WARNINGS

None

### EXAMPLE

```c
void  OSInitHook (void)                                        /* See OS_CPU_C.C  */
{
    /* Perform any initialization code necessary by the port */
}
```
