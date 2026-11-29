# A-79 OSTickISR()

void OSTickISR (void)

| File | Called from | Code enabled by |
|---|---|---|
| OS_CPU_A.ASM | Tick interrupt | N/A |

OSTickISR() is invoked by the tick interrupt, and the function is generally written in assembly language. However, this depends on how interrupts are handled by the processor. (see Chapter 9, “Interrupt Management” on page 165).

# ARGUMENTS

None

# RETURNED VALUES

None

# NOTES/WARNINGS

None

# EXAMPLE

The code below indicates how to write OSTickISR() if all interrupts vector to a common location, and the interrupt handler simply calls OSTickISR(). As indicated, this code can be written completely in C and can be placed either in OS_CPU_C.C of the µC/OS-III port, or in the board support package (BSP.C) and be reused by applications using the same BSP.

```
void OSTickISR (void)
{
   Clear the tick interrupt;
   OSTimeTick();
}
```