F3.6(4) The .OSTCBStkPtr field in the OS_TCB points to the top-of-stack of the task to resume.

F3.6(5) The stack of the task to resume contains the desired register values to load into the CPU. These values could have been saved by a previous context switch, as we will see shortly. For the time being, let's simply assume that they have the desired values.

Figure 3.7 shows the state of the variables and data structures after calling OS_TASK_SW() and after saving the context of the task to suspend.

# Figure 3.7 Saving the current task's context.

![](bbox=[0.13, 0.25, 0.85, 0.66])

F3.7(1) Calling OS_TASK_SW() invokes the software interrupt instruction, which forces the processor to save the current value of the PSW and the PC onto the current task's stack. The processor then vectors to the software interrupt handler, which is responsible for completing the remaining steps of the context switch.

F3.7(2) The software interrupt handler starts by saving the general purpose registers, R1, R2, R3, and R4, in this order.

F3.7(3) The stack pointer register is then saved into the current task's OS_TCB. At this point, both the CPU's SP register and OSTCBCur->OSTCBStkPtr are pointing to the same location into the current task's stack.

Figure 3.8 shows the state of the variables and data structures after executing the last part of the context-switch code.