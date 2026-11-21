+   L13.15(4) Depending on the source of the interrupt, the interrupting device might need to be cleared to acknowledge the interrupt.

+   L13.15(5) You might want to re-enable interrupts at this point in order to allow higher priority interrupts to be recognized. This step is optional because you might not want to allow nested interrupts because they consume stack space.

+   L13.15(6) OSTickISR() must call OSTimeTick(), which is responsible for maintaining µC/OS-II's internal timers. The timers allow tasks to be suspended for a certain amount of time or allow timeouts on PEND-type calls.

+   L13.15(7) Because we are done servicing this ISR, we need to call OSIntExit(). As you probably remember, OSIntExit() determines whether a higher priority task has been made ready to run because of this ISR. If a higher priority task is ready to run, OSIntExit() does not return to the interrupted task but instead performs context switch to this higher priority task.

+   L13.15(8) If there is no higher priority task, then OSIntExit() returns, and we simply restore the CPU registers from the values stacked at the beginning of the ISR. Again, the registers must be restored in the reverse order.

+   L13.15(9) OSTickISR() needs to execute a return from interrupt in order to resume execution of the interrupted task.

# 13.05.04 OSIntCtxSw()

OSIntCtxSw() is called by OSIntExit() to perform a context switch from an ISR. Because ‘OSIntCtxSw()’ is called from an ISR, we assume that all the processor registers are properly saved onto the interrupted task’s stack (see Section 13.05.03, “OSTickISR()”).

The pseudocode for OSIntCtxSw() is shown in Listing 13.16. This code must be written in assembly language because you cannot access CPU registers directly from C. If your C compiler supports in-line assembly, put the code for OSIntCtxSw() in OS_CPU_C.C instead of OS_CPU_A.ASM. You should note that this pseudocode is for v2.51 (and higher) because prior to v2.51, OSIntCtxSw() required a few extra steps. If you have a port that was done for a version prior to v2.51, I highly recommend that you change it to match the algorithm shown in Listing 13.16.

A lot of the code is identical to OSCtxSw() except that we don’t save the CPU registers onto the current task because that’s already done by the ISR. In fact, you can reduce the amount of code in the port by jumping to the appropriate section of code in OSCtxSw() if you want. Because of the similarity between OSCtxSw() and OSIntCtxSw(), after you figure out how to do OSCtxSw(), you have automatically figured out how to do OSIntCtxSw()!

# Listing 13.16 Pseudocode for OSIntCtxSw() for v2.51 and higher.

```
void OSIntCtxSw(void)
{
    Call user-definable OSTaskSwHook();
    OSTCBCur = OSTCBHighRdy;
    OSPrioCur = OSPrioHighRdy;
    Get the stack pointer of the task to resume:
```