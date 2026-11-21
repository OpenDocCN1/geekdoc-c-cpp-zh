# # PC_SetTickRate()

void PC_SetTickRate(INT16U freq)

PC_SetTickRate() is used to change the PC's tick rate from the standard 18.20648Hz to something faster. A tick rate of 200Hz is a multiple of 18.20648Hz (the multiple is 11).

# ## Arguments

+   - freq is the desired frequency of the ticker.

# ## Returned Values

none

# ## Notes/Warnings

+   1. You can only make the ticker faster than 18.20648Hz.
+   2. The higher the frequency, the more overhead you impose on the CPU.

# ## Example

```
void Task (void *pdata)
{
    .
    .
    .
    OS_ENTER_CRITICAL();
    PC_VectSet(0x08, OSTickISR);
    PC_SetTickRate(400);      /* Reprogram PC's tick rate to 400 Hz */
    OS_EXIT_CRITICAL();
    .
    .
    .
    for (;;) {
        .
        .
        .
    }
}
```