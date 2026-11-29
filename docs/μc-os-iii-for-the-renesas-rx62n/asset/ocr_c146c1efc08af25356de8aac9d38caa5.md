If an ISR does not need to signal or send a message to a task, it is called a *Non Kernel Aware* ISR. In other words, all the work that needs to be done in response to the interrupt is handle in the ISR itself.

Listing A-22 shows an example of a non kernel aware ISR.

```
MyNonKernelAwareISR:
    PUSHM   R7-R7?      ; save the registers on the stack       (1)

    MOV.L   #_PythonKernelISR_Handler, R5
    JSR     R5          ; MyNonKernelAwareISR_Handler();       (2)

    POPM    R7-R7?      ; restore registers from stack       (3)

    RTE                               (4)
```

# Listing A-22 Non Kernel Aware ISR

+   LA-22(1) The ISR needs to save all the CPU registers onto the interrupted task's stack. The question marks indicate that only modified registers need to be saved by the ISR itself.

+   LA-22(2) The ISR can then handle the interrupting device directly in assembly language, or call a C function to handle the interrupting device. The handler should clear the interrupt source as needed by the interrupting device.

+   LA-22(3) The ISR restores all the CPU registers which were pushed onto the interrupted task's stack. This must be the same registers and in the same order as those that were pushed at the beginning of the ISR.

+   LA-22(4) Finally, the ISR performs a return from interrupt to resume the interrupted code.

Non kernel aware interrupts are typically used when the ISR is very short, and for high rate interrupts. In other words, for interrupts that occur very often and that have little processing to do.