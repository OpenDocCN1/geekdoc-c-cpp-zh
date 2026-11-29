# A-65 OSTaskRegGet()

```
OS_REG  OSTaskRegGet (OS_TCB  *p_tcb,
                      OS_REG_ID id,
                      OS_ERR   *p_err)
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| OS_TASK.C | Task only | OS_CFG_TASK_REG_TBL_SIZE > 0 |

µC/OS-III allows the user to store task-specific values in task registers. Task registers are different than CPU registers and are used to save such information as “errno,” which are common in software components. Task registers can also store task-related data to be associated with the task at run time such as I/O register settings, configuration values, etc. A task may have as many as OS_CFG_TASK_REG_TBL_SIZE registers, and all registers have a data type of OS_REG. However, OS_REG can be declared at compile time (see OS_TYPE.h) to be nearly anything (8-, 16-, 32-, 64-bit signed or unsigned integer, or floating-point).

As shown below, a task is register is changed by calling OSTaskRegSet() and read by calling OSTaskRegGet(). The desired task register is specified as an argument to these functions and can take a value between 0 and OS_CFG_TASK_REG_TBL_SIZE-1.

![](bbox=[0.156, 0.583, 0.843, 0.823])