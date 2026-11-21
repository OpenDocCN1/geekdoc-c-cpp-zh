contents of all of the CPU registers. The context-switch code simply needs to save the register values of the task being preempted and load into the CPU the values of the registers for the task to resume. OS_TASK_SW() is a macro that normally invokes a microprocessor software interrupt because µC/OS-II assumes that context switching will be done by interrupt-level code. What µC/OS-II thus needs is a processor instruction that behaves just like a hardware interrupt (thus the name software interrupt). A macro is used to make µC/OS-II portable across multiple platforms by encapsulating the actual processor-specific software interrupt mechanism. Chapter 13, “Porting µC/OS-II” discusses how to implement OS_TASK_SW().

Figure 3.6 shows the state of some µC/OS-II variables and data structures just prior to calling OS_TASK_SW(). For sake of discussion, I created a fictitious CPU containing seven registers:

+   - A stack pointer (SP)
+   - A program counter (PC)
+   - A processor status word (PSW)
+   - Four general purpose registers (R1, R2, R3, and R4)

# Figure 3.6 µC/OS-II structures when OS_TASK_SW() is called.

![](bbox=[0.05, 0.38, 0.85, 0.8])

+   - F3.6(1) OSTCBCur points to the OS_TCB of the task being suspended (the low priority task).
+   - F3.6(2) The CPU's stack pointer (SP register) points to the current top-of-stack of the task being preempted.
+   - F3.6(3) OSTCBHighRdy points to the OS_TCB of the task that will execute after completing the context switch.