# 13.05.01 OSSStartHighRdy()

OSSStartHighRdy() is called by OSSStart() to start the highest priority task ready to run. The pseudocode for this function is shown in Listing 13.12. You need to convert this pseudocode to assembly language.

# Listing 13.12 Pseudocode for OSSStartHighRdy().

```
void OSSStartHighRdy (void)
{
    Call user definable OSTaskSwHook();                  (1)
    OSRunning = TRUE;                                    (2)
    Get the stack pointer of the task to resume:         (3)
        Stack pointer = OSTCBHighRdy->OSTCBStkPtr;

    Restore all processor registers from the new task's stack; (4)
    Execute a return from interrupt instruction;         (5)
}
```

+   L13.12(1) OSSStartHighRdy() must call OSTaskSwHook(). However, OSSStartHighRdy() only does half a context switch — you are only restoring the registers of the highest priority task and **not** saving the register of a task. OSTaskSwHook() needs to examine OSRunning to tell whether OSTaskSwHook() was called from OSSStartHighRdy() (OSRunning is FALSE) or from a regular context switch (OSRunning is TRUE).

+   L13.12(2) OSSStartHighRdy() sets OSRunning to TRUE before the highest priority task is restored but after calling OSTaskSwHook().
+   
+   You should note that I should have placed the previous two statements in OSSStart() instead of requiring that you place them in OSSStartHighRdy() because they don't need to be done in assembly language. Unfortunately, I didn't notice this fact when I first wrote OSSStart(). If I were to change OSSStart() at this point, a large number of ports might not work properly. I have thus decided to leave these statements in OSSStartHighRdy() in order to avoid a lot of e-mail messages!

+   L13.12(3) OSSStartHighRdy() then needs to load the stack pointer of the CPU with the top-of-stack pointer of the highest priority task. OSSStartHighRdy() assumes that OSTCBHighRdy points to the OS_TCB of the task with the highest priority. To simplify things, the stack pointer is always stored at the beginning of the OS_TCB. In other words, the stack pointer of the task to resume is always stored at offset 0 in the OS_TCB.

+   L13.12(4) In µC/OS-II, the stack frame for a ready task always looks as if an interrupt has just occurred and all processor registers have been saved onto it. To run the highest priority task, all you need to do is restore all processor registers from the task's stack in the proper order and execute a return from interrupt. In this step, OSSStartHighRdy() retrieves the contents of all the CPU registers from the stack. It's important to pop the registers in the reverse order from the way they were placed onto the stack by OSTaskStkInit() (see Section 13.04.01, “OSTaskStkInit()”).

+   L13.12(5) The last step is to execute a return-from-interrupt instruction, which causes the CPU to retrieve the program counter and possibly the CPU flags register (also called the status