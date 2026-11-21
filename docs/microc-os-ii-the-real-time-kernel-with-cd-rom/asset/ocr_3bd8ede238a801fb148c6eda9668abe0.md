# OSTimeTickHook()

```
void OSTimeTickHook(void)
```

| File | Called from | Code enabled in OS_CPU_C.Cif |
|---|---|---|
| OS_CPU_C.C | OSTimeTick() | OS_CPU_HOOKS_EN == 1 |

This function is called by OSTimeTick(), which in turn is called whenever a clock tick occurs. OSTimeTickHook() is called immediately upon entering OSTimeTick() and allows execution of time-critical code in your application. You can also use this function to trigger an oscilloscope for debugging, trigger a logic analyzer, or establish a breakpoint for an emulator.

# Arguments

none

# Return Values

none

# Notes/Warnings

+   1. OSTimeTick() is generally called by an ISR, so the execution time of the tick ISR is increased by the code you provide in this function. Interrupts might or might not be enabled when OSTimeTickHook() is called, depending on how the processor port has been implemented. If interrupts are disabled, this function affects interrupt latency.

# Example

```
void OSTimeTickHook (void)
{
    /* Trigger an oscilloscope */
}
```