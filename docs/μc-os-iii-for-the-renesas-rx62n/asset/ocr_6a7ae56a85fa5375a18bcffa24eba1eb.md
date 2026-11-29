LA-13(8) The CPU registers of the new task are restored into the CPU by the OS_CTX_RESTORE macro.

LA-13(9) The new task is resumed by performing a return from exception.

# A-3-3 OS_CPU_A.SRC – OSIntCtxSw()

OSIntCtxSw() is called by OSIntExit() to perform a context switch at the completion of the last nested ISR. OSIntCtxSw() is called directly by OSIntExit(). Listing A-14 shows the code for OSIntCtxSw(), which is also shown in pseudo-code for simplicity.

```
_OSIntCtxSw;
OSIntCtxSwHook(); (1)
OSTCBCurPtr = OSCTCBHighRdy; (2)
OSPrioCur = OSPrioHighRdy; (3)
SP = *OSCBHighRdy->stkPtr; (4)
Restore the CPU registers; (5)
Return from interrupt/exception; (6)
```

Listing A-14 OS_CPU_A.SRC – OSIntCtxSw()

LA-14(1) OSIntCtxSw() starts by calling the task switch hook (see section A-2-8 on page 842). The OSIntCtxSw() does not need to save the CPU registers of the interrupted task, because they are assumed to have already been saved by the ISR entry code.

LA-14(2) The current task will now be the highest priority task, which is pointed to by OSTCBHighRdyPtr.

LA-14(3) The new priority is copied to the current priority.

LA-14(4) OSIntCtxSw() then loads the stack pointer with the new top-of-stack, which is found in the OS_TCB of the new highest priority task.

LA-14(5) The CPU registers of the new task are restored into the CPU by the OS_CTX_RESTORE macro.

LA-14(6) The new task is resumed by performing a return from exception.