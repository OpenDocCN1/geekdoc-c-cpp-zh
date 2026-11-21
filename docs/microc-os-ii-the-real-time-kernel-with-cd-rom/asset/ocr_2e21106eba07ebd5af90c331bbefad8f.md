The code is shown in Listing 15.16 and is identical to the OSIntCtxSw() presented in Chapter 14. The floating-point registers are handled by OSTaskSwHook(). Figure 15.5 shows the context-switch process from OSIntCtxSw()’s point of view.

# Figure 15.5 80x86 stack frames and FPU storage during an interrupt-level context switch.

![](bbox=[0.04, 0.2, 0.9, 0.63])

As in Chapter 14, let’s assume that the processor receives an interrupt. Let’s also suppose that interrupts are enabled. The processor completes the current instruction and initiates an interrupt-handling procedure.

+   F15.5(1) The 80x86 automatically pushes the processor’s SW register, followed by the return address of the interrupted task, onto the stack. The CPU then vectors to the proper ISR. µC/OS-II requires that your ISR begin by saving the rest of the processor’s integer registers. After the registers are saved, µC/OS-II requires that you also save the contents of the stack pointer in the task’s OS_TCB.

Your ISR then needs either to call OSIntEnter() or to increment the global variable OSIntNesting by one. At this point, we can assume that the task is suspended and that we could, if needed, switch to a different task.

The ISR can now start servicing the interrupting device and possibly make a higher priority task ready. This action occurs if the ISR sends a message to a task by calling OSFlagPost(), OSMboxPost(), OSMboxPostOpt(), OSQPostFront(), OSQPost(), or OSQPostOpt(). A higher priority task can also be resumed if the ISR calls OSTaskResume(), OSTimeTick(), or OSTimeDlyResume().