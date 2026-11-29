
- OS_ERR_TMR_INVALID: When passing a NULL pointer for the p_tmr argument.
- OS_ERR_TMR_INVALID_OPT: if the user did not specify a valid option.
- OS_ERR_TMR_INVALID_STATE: the timer is in an invalid state.
- OS_ERR_TMR_ISR: if calling this function from an ISR.
- OS_ERR_TMR_NO_CALLBACK: if the timer lacks a callback function. This should be specified when the timer is created.
- OS_ERR_TMR_STOPPED: if the timer is currently stopped.

### RETURNED VALUES

- DEF_TRUE: if the timer was stopped (even if it was already stopped).
- DEF_FALSE: if an error occurred.

### NOTES/WARNINGS

- Examine the returned error code to make ensure the results from this function are valid.
- Do not call this function from an ISR.
- The callback function is not called if the timer is already stopped.

### EXAMPLE

```
OS_TMR  CloseDoorTmr;

void Task (void *p_arg)
{
    OS_ERR  err;

    (void)&p_arg;

    while (DEF_ON) {
        OSTmrStop(&CloseDoorTmr,
                 OS_OPT_OPT_CALLBACK,
                 (void *)0,
                 &err);
        /* Check "err" */
    }
}
```

## A-93 OSVersion()

```
CPU_INT16U OSVersion (OS_ERR *p_err);
```

| File | Called from | Code enabled by |
|---|---|---|
| os_core.c | Task or ISR | N/A |

OSVersion() obtains the current version of µC/OS-III.

### ARGUMENTS

p_err is a pointer to a variable that contains an error code returned by this function.
Currently, OSVersion() always return:

OS_ERR_NONE

### RETURNED VALUE

The version is returned as x.yy multiplied by 10000. For example, v3.00.00 is returned as 30000.

### NOTES/WARNINGS

None

### EXAMPLE

```
void TaskX(void *p_arg)
{
    CPU_INT16U os_version;
    OS_ERR err;

    while (DEF_ON) {
        ;
        os_version = OSVersion(&err); /* Obtain uC/OS-III's version */
        /* Check "err" */
        ;
    }
}
```

## Appendix A

Three (3) files are used to configure µC/OS-III as highlighted in Figure B-1: OS_CFG.H, OS_TYPE.H, and OS_CFG_APP.H.

Table B-1 shows where these files are typically located on your computer.

| File | Directory |
| :--- | :--- |
| OS_CFG.H | \Micrium\Software\uCOS-III\Cfg\Template |
| OS_CFG_APP.H | \Micrium\Software\uCOS-III\Cfg\Template |
| OS_TYPE.H | \Micrium\Software\uCOS-III\Source |

Table B-1 Configuration files and directories

- µC/OS-III Configuration
  - (1) OS_CFG.H
  - (3) OS_CFG_APP.H

- Application Code
  - APP.C
  - APP.H

- µC/OS-III
  - CPU Independent
  - (2) OS_CFG_APP.C
  - OS_TYPE.H
  - OS_CFG.C
  - OS_DBG.C
  - OS_FLAGS.C
  - OS_MEM.C
  - OS_MUTEX.C
  - OS_MSG.C
  - OS_MUTEX.C
  - OS_PEND_MULTI.C
  - OS_PRIO.C
  - OS_Q.C
  - OS_SEM.C
  - OS_STAT.C
  - OS_TASK.C
  - OS_TICK.C
  - OS_TIME.C
  - OS_TMR.C
  - OS.H

- µC/LIB
  - Libraries
  - LIB_ASCII.C
  - LIB_ASCII.H
  - LIB_DEF.H
  - LIB_MATH.C
  - LIB_MATH.H
  - LIB_MEM_A.ASM
  - LIB_MEM.C
  - LIB_MEMA.H
  - LIB_STR.C
  - LIB_STR.H

- µC/OS-III
  - CPU Specific
  - OS_CPU.H
  - OS_CPU_A.ASM
  - OS_CPU_C.C

- µC/CPU
  - CPU Specific
  - CPU.H
  - CPU_A.ASM
  - CPU_CORE.C

- BSP
  - Board Support Package
  - BSP.C
  - BSP.H

- CPU
  - *.C
  - *.H

Software/Firmware

Hardware

### CPU

### Timer

### Interrupt Controller

### FB-1(1) µC/OS-III Features (OS_CFG.H):

OS_CFG.H is used to determine which features are needed from µC/OS-III for an application (i.e., product). Specifically, this file allows a user to determine whether to include semaphores, mutexes, event flags, run-time argument checking, etc. If µC/OS-III is provided in linkable object form, the available features are determined in advance.

If using a pre-compiled µC/OS-III library, make sure to use the same OS_CFG.H file used to build this library so that all the data types properly match up.

### FB-1(2) µC/OS-III Data Types (OS_TYPE.H):

OS_TYPE.H establishes µC/OS-III-specific data types used when building an application. It specifies the size of variables used to represent task priorities, the size of a semaphore count, and more. This file contains recommended data types for µC/OS-III, however these can be altered to make better use of the CPU’s natural word size. For example, on some 32-bit CPUs, it is better to declare boolean variables as 32-bit values for performance considerations, even though an 8-bit quantity is more space efficient (assuming performance is more important than footprint).

The port developer typically makes those decisions, since altering the contents of the file requires a deep understanding of the CPU and, most important, how data sizes affect µC/OS-III.

If using a pre-compiled µC/OS-III library, make sure to use the same OS_TYPE.H file used to build this library so that all the data types properly match up.

### FB-1(3) µC/OS-III Stacks, Pools and other data sizes (OS_CFG_APP.H):

µC/OS-III can be configured at the application level through #define constants in OS_CFG_APP.H even if µC/OS-III is provided in linkable object form. The #defines allows a user to specify stack sizes for all µC/OS-III internal tasks: the idle task, statistic task, tick task, timer task, and the ISR handler task.

OS_CFG_APP.H also allows users to specify task priorities (except for the idle task since it is always the lowest priority), the tick rate, tick wheel size, the timer wheel size, and more.

You can simply copy OS_CFG_APP.H into the project directory and alter the contents of this file for the application. Once altered, simply re-compile OS_CFG_APP.C, and link the object file produced by the compiler with the rest of the µC/OS-III application. OS_CFG_APP.C “maps” the #define constants defined in OS_CFG_APP.H to variables (placed in code space, i.e., ROM) that µC/OS-III uses at initialization. This process is necessary to allow using µC/OS-III in linkable object form. µC/OS-III licensees will have full source code for µC/OS-III.

The contents of the three configuration files will be described in the following sections.

## B-1 µC/OS-III FEATURES (OS_CFG.H)

Compile-time configuration allows users to determine which features to enable and those features that are not needed. This assumes that the user has the µC/OS-III source code. With compile-time configuration, the code and data sizes of µC/OS-III (i.e., its footprint) can be reduced by enabling only the desired functionality.

Compile-time configuration is accomplished by setting a number of #define constants in a file called OS_CFG.H that the application is expected to provide. With the full source code for µC/OS-III, simply copy OS_CFG.H into the application directory and change the copied file to satisfy the application’s requirements. This way, OS_CFG.H is not recreated from scratch.

The compile-time configuration #defines are listed below in alphabetic order and are not necessarily found in this order in OS_CFG.H.

### OS_CFG_APP_HOOKS_EN

When set to 1, this #define specifies that application-defined hooks can be called from µC/OS-III’s hooks. This allows the application code to extend the functionality of µC/OS-III. Specifically:

| The µC/OS-III hook ... | Calls the Application-define hook through... |
|---|---|
| OSIdleTaskHook() | OS_AppIdleTaskHookPtr |
| OSInitHook() | None |
| OSStatTaskHook() | OS_AppStatTaskHookPtr |
| OSTaskCreateHook() | OS_AppTaskCreateHookPtr |
| OSTaskDelHook() | OS_AppTaskDelHookPtr |
| OSTaskReturnHook() | OS_AppTaskReturnHookPtr |
| OSTaskSwHook() | OS_AppTaskSwHookPtr |
| OSTimeTickHook() | OS_AppTimeTickHookPtr |

Application hook functions could be declared as shown in the code below.

```
void App_OS_TaskCreateHook (OS_CB *p_tcb)
{
    /* Your code here */
}

void App_OS_TaskDelHook (OS_CB *p_tcb)
{
    /* Your code here */
}

void App_OS_TaskReturnHook (OS_CB *p_tcb)
{
    /* Your code here */
}

void App_OS_IdleTaskHook (void)
{
    /* Your code here */
}

void App_OS_StatTaskHook (void)
{
    /* Your code here */
}

void App_OS_TaskSwHook (void)
{
    /* Your code here */
}

void App_OS_TimeTickHook (void)
{
    /* Your code here */
}
```

It's also up to a user to set the value of the pointers so that they point to the appropriate functions as shown below. The pointers do not have to be set in main(), but set them after calling OSInit().
