
- L13.13(2) After all CPU registers are on the stack of the task to suspend, OSCtxSw() saves the stack pointer into the task's OS_TCB.

- L13.13(3) OSCtxSw() calls OSTaskSwHook() in case your port needs to extend the functionality of a context switch. Note that OSTaskSwHook() is always called whether this function is declared in OS_CPU_C.C or elsewhere.

- L13.13(4) OSCtxSw() then needs to make the pointer to the current OS_TCB point to the OS_TCB of the task being resumed. In other words, the new task becomes the current task.

- L13.13(5) OSCtxSw() needs to copy the new task's priority into the current task priority.

- L13.13(6) The new task's stack pointer is then retrieved from the new task's OS_TCB.

- L13.13(7) OSCtxSw() then needs to restore the value of the CPU registers for the task that is being resumed. You must restore the registers in exactly the reverse order as they were saved. For example, if your processor has four registers called R1, R2, R3, and R4 and you saved them in that order, then you must retrieve them starting from R4 and ending with R1.

- L13.13(8) Because the value of the high priority task's program counter (and possibly the status register) are still on the stack, a return from interrupt causes the program counter and status register to be popped off the stack and loaded into the CPU. This action causes your task code to be resumed.

You can see an animation of a context switch for an Intel 80x86 CPU by visiting www.uCOS-II.com.

## 13.05.03 OSTickISR()

µC/OS-II requires you to provide a periodic time source to keep track of time delays and timeouts. A tick should occur between 10 and 100 times per second, or Hertz. To provide an appropriate time source, either dedicate a hardware timer or obtain 50/60Hz from an AC power line.

You must enable tick interrupts after multitasking has started, that is, after calling OSStart(). Note that you really can't do this because OSStart() never returns. However, you can and should initialize and tick interrupts in the first task that executes following a call to OSStart(). This task is the highest priority that you create before calling OSStart(). A common mistake is to enable ticker interrupts between calling OSInit() and OSStart(), as shown in Listing 13.14. This issue is a problem because the tick interrupt could be serviced before µC/OS-II starts the first task and, at that point, µC/OS-II is in an unknown state and your application can crash.

## Listing 13.14 Incorrect place to start the tick interrupt.

```
void main(void)
{
    .
    .
    .
    OSInit();        /* Initialize µC/OS-II         */
    .
    .
    .
    /* Application initialization code ...   */
    /* ... Create at least one task by calling OSTaskCreate() */
    .
    .
    Enable TICKER interrupts; /* DO NOT DO THIS HERE!!!
    .
    .
    OSStart(); /* Start multitasking
}
```

The pseudocode for the tick ISR is shown in Listing 13.15. This code must be written in assembly language because you cannot access CPU registers directly from C.

## Listing 13.15 Pseudocode for tick ISR.

```
void OSTickISR(void)
{
   Save processor registers;                                    (1)
   Call OSIntEnter() or increment OSIntNesting;                 (2)
   if (OSIntNesting == 1) {                                     (3)
      OSTCBCur->OSTCBStkPtr = Stack Pointer;
   }
   Clear interrupting device;                                   (4)
   Re-enable interrupts (optional);                             (5)
   OSTimeTick();                                                (6)
   OSIntExit();                                                 (7)
   Restore processor registers;                                 (8)
   Execute a return from interrupt instruction;                 (9)
}
```

- L13.15(1) The tick ISR (as with any ISR) needs to save all the CPU registers onto the current task’s stack. Of course, they need to be saved in the same order as they are placed in OSTaskStkInit().

- L13.15(2) It is assumed that interrupts are disabled at this point so you can directly increment OSIntNesting without fear of data corruption from another ISR. In the past, I recommended that you call OSIntEnter(), which handles the increment. At the time, I wanted to encapsulate the increment in case I needed to do more processing at the beginning of the ISR. It turns out that I added a boundary check in OSIntEnter() to ensure that interrupt nesting never exceeds 255 levels. If don’t expect to nest this deep, you can increment OSIntNesting without this boundary check. If you want to be safe, simply call OSIntEnter(). However, calling OSIntEnter() adds overhead to the ISR. It’s up to you to decide which way you want to implement your port.

- L13.15(3) The tick ISR then needs to check the value of OSIntNesting, and, if it’s one, you need to save the contents of the stack pointer into the current task’s OS_TCB. This step has been added in v2.51, and, although it complicates the ISR slightly, it does make a port more compiler-independent.

- L13.15(4) Depending on the source of the interrupt, the interrupting device might need to be cleared to acknowledge the interrupt.

- L13.15(5) You might want to re-enable interrupts at this point in order to allow higher priority interrupts to be recognized. This step is optional because you might not want to allow nested interrupts because they consume stack space.

- L13.15(6) OSTickISR() must call OSTimeTick(), which is responsible for maintaining µC/OS-II's internal timers. The timers allow tasks to be suspended for a certain amount of time or allow timeouts on PEND-type calls.

- L13.15(7) Because we are done servicing this ISR, we need to call OSIntExit(). As you probably remember, OSIntExit() determines whether a higher priority task has been made ready to run because of this ISR. If a higher priority task is ready to run, OSIntExit() does not return to the interrupted task but instead performs context switch to this higher priority task.

- L13.15(8) If there is no higher priority task, then OSIntExit() returns, and we simply restore the CPU registers from the values stacked at the beginning of the ISR. Again, the registers must be restored in the reverse order.

- L13.15(9) OSTickISR() needs to execute a return from interrupt in order to resume execution of the interrupted task.

## 13.05.04 OSIntCtxSw()

OSIntCtxSw() is called by OSIntExit() to perform a context switch from an ISR. Because ‘OSIntCtxSw()’ is called from an ISR, we assume that all the processor registers are properly saved onto the interrupted task’s stack (see Section 13.05.03, “OSTickISR()”).

The pseudocode for OSIntCtxSw() is shown in Listing 13.16. This code must be written in assembly language because you cannot access CPU registers directly from C. If your C compiler supports in-line assembly, put the code for OSIntCtxSw() in OS_CPU_C.C instead of OS_CPU_A.ASM. You should note that this pseudocode is for v2.51 (and higher) because prior to v2.51, OSIntCtxSw() required a few extra steps. If you have a port that was done for a version prior to v2.51, I highly recommend that you change it to match the algorithm shown in Listing 13.16.

A lot of the code is identical to OSCtxSw() except that we don’t save the CPU registers onto the current task because that’s already done by the ISR. In fact, you can reduce the amount of code in the port by jumping to the appropriate section of code in OSCtxSw() if you want. Because of the similarity between OSCtxSw() and OSIntCtxSw(), after you figure out how to do OSCtxSw(), you have automatically figured out how to do OSIntCtxSw()!

## Listing 13.16 Pseudocode for OSIntCtxSw() for v2.51 and higher.

```
void OSIntCtxSw(void)
{
    Call user-definable OSTaskSwHook();
    OSTCBCur = OSTCBHighRdy;
    OSPrioCur = OSPrioHighRdy;
    Get the stack pointer of the task to resume:
    Stack pointer = OSTCBHighRdy->OSTCBStkPtr;
    Restore all processor registers from the new task's stack;
    Execute a return from interrupt instruction;
}
```

Listing 13.17 shows the pseudocode for OSIntCtxSw() for a port made for a version of µC/OS-II prior to v2.51. You should recognize such a port because of the added two items before calling OSTaskSwHook(): L13.17(1) and L13.17(2). ISRs for such a port also do not have the statements shown in L13.15(3) to save the stack pointer into the OS_TCB of the interrupted task. Therefore, OSIntCtxSw() had to do these operations [again, L13.17(1) and L13.17(2)]. However, because the stack pointer was not pointing to the proper stack-frame location (when OSIntCtxSw() starts executing, the return address of OSIntExit() and OSIntCtxSw() were placed on the stack by the calls), the stack pointer needed to be adjusted. The solution was to add an offset to the stack pointer. The value of this offset was dependent on the compiler options and generated more e-mail messages than I expected or cared for. One of these e-mail messages was from a clever individual named Nicolas Pinault who pointed out how this stack-adjustment business could all be avoided as previously described. Because of Nicolas, µC/OS-II is no longer dependent on compiler options. Thanks again Nicolas!

## Listing 13.17 Pseudocode for OSIntCtxSw() prior to v2.51.

```
void OSIntCtxSw(void)
{
    Adjust the stack pointer to remove calls to:             (1)
    OSIntExit();
    OSIntCtxSw();

    Save the current task's stack pointer into the current task's OS_TCB:   (2)
    OSTCBCur->OSTCBStkPtr = Stack Pointer;

    Call user-definable OSTaskSwHook();
    OSTCBCur = OSTCBHighRdy;
    OSPrioCur = OSPrioHighRdy;

    Get the stack pointer of the task to resume:
    Stack pointer = OSTCBHighRdy->OSTCBStkPtr;
    Restore all processor registers from the new task's stack;
    Execute a return from interrupt instruction;
}
```

## 13.06 Testing a Port

After you have a port of µC/OS-II for your processor, you need to verify its operation. This part is probably the most complicated part of writing a port. You should test your port without application code. In other words, test the operations of the kernel by itself. There are two reasons to do this. First, you don't
