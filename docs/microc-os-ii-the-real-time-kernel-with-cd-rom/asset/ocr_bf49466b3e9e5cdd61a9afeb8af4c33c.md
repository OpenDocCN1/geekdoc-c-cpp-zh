register) from the stack. This action causes the CPU to resume execution at the first instruction of the highest priority task.

Remember that before you can call OSSStart(), however, you must have created at least one of your tasks [see OSTaskCreate() and OSTaskCreateExt()].

# 13.05.02 OSCtxSw()

A task-level context switch is accomplished by issuing a software-interrupt instruction or, depending on the processor, executing a TRAP instruction. The interrupt service routine, trap, or exception handler must vector to OSCtxSw().

The sequence of events that leads µC/OS-II to vector to OSCtxSw() begins when the current task calls a service provided by µC/OS-II, which causes a higher priority task to be ready to run. At the end of the service call, µC/OS-II calls OS_Sched(), which concludes that the current task is no longer the most important task to run. OS_Sched() loads the address of the highest priority task into OSTCBHighRdy and then executes the software interrupt or TRAP instruction by invoking the macro OS_TASK_SW(). Note that the variable OSTCBCur already contains a pointer to the current task’s, OS_TCB. The software interrupt instruction (or TRAP) forces some of the processor registers (most likely the return address and the processor’s status word) onto the current task’s stack and then the processor vectors to OSCtxSw().

The pseudocode for OSCtxSw() is shown in Listing 13.13. This code must be written in assembly language because you cannot access CPU registers directly from C. Note that interrupts are disabled during OSCtxSw() and also during execution of the user-definable function OSTaskSwHook(). When OSCtxSw() is invoked, it is assumed that the processor’s program counter (PC) and possibly the flag register (or status register) are pushed onto the stack by the software-interrupt instruction, which is invoked by the OS_TASK_SW() macro.

# Listing 13.13 Pseudocode for OSCtxSw().

```
void OSCtxSw(void)
{
    Save processor registers; (1)
    Save the current task’s stack pointer into the current task’s OS_TCB: (2)
        OSTCBCur->OSTCBStkPtr = Stack pointer;
    OSTaskSwHook(); (3)
    OSTCBCur = OSTCBHighRdy; (4)
    OSPrioCur = OSPrioHighRdy; (5)
    Get the stack pointer of the task to resume: (6)
        Stack pointer = OSTCBHighRdy->OSTCBStkPtr;
    Restore all processor registers from the new task’s stack; (7)
    Execute a return from interrupt instruction; (8)
}
```

L13.13(1) OSCtxSw() saves all the processor registers (except the ones already saved by the software interrupt) in the same order in which OSTaskStkInit() placed them on the stack by.