# OSTimeGet()

INT32U OSTimeGet(void);

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 5 | OS_TIME.C | Task or ISR | N/A |

OSTimeGet() obtains the current value of the system clock. The system clock is a 32-bit counter that counts the number of clock ticks since power was applied or since the system clock was last set.

# Arguments

none

# Returned Value

The current system clock value (in number of ticks).

# Notes/Warnings

none

# Example

```
void TaskX (void *pdata)
{
    INT32U clk;

    for (;;) {
        .
        .
        clk = OSTimeGet(); /* Get current value of system clock */
        .
        .
    }
}
```