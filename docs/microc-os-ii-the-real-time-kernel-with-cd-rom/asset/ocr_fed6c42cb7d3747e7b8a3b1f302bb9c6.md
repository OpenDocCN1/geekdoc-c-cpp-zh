# OSTaskIdleHook()

```
void OSTaskIdleHook(void)
```

| File | Called from | Code enabled in OS_CPU_C.Cif |
| :--- | :--- | :--- |
| OS_CPU_C.C | OS_TaskIdle() | OS_CPU_HOOKS_EN == 1 |

This function is called by the idle task [OS_TaskIdle()] when no other higher priority task is ready to run. OSTaskIdleHook() can be used to force the CPU in low-power mode for battery-operated products to conserve energy when none of your tasks need to be serviced.

# Arguments

none

# Return Values

none

# Notes/Warnings

+   1. OSTaskIdleHook() is called with interrupts enabled.

# Example

```
void OSTaskIdleHook (void)
{
    /* Put the CPU in low power mode. */
}
```