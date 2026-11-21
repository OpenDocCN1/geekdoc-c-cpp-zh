OS_STACK_GROWTH in OS_CPU.H of the processor you are using) because you must pass the task's top-of-stack to OSTaskCreate(), which can be either the lowest or the highest memory location of the stack.

+   - L4.1(6) After OSTaskStkInit() has completed setting up the stack, OSTaskCreate() calls OS_TCBInit() to obtain and initialize an OS_TCB from the pool of free OS_TCBs. The code for OS_TCBInit() was described in Section 3.03, "Task Control Blocks (OS_TCB)" and is found in OS_CORE.C instead of OS_TASK.C.
+   - L4.1(7)
+   - L4.1(8) Upon return from OS_TCBInit(), OSTaskCreate() checks the return code and, upon success, increments OSTaskCtr, which keeps track of the number of tasks created.
+   - L4.1(11) If OS_TCBInit() failed, the priority level is relinquished by setting the entry in OSTCBPrioTbl[prio] to 0.
+   - L4.1(9)
+   - L4.1(10) Finally, if OSTaskCreate() is called from a task (i.e., OSRunning is set to TRUE), the scheduler is called to determine whether the created task has a higher priority than its creator. Creating a higher priority task results in a context switch to the new task. If the task was created before multitasking has started [i.e., you did not call OSStart() yet], the scheduler is not called.

# 4.01 Creating a Task, OSTaskCreateExt()

Creating a task using OSTaskCreateExt() offers more flexibility but at the expense of additional overhead. The code for OSTaskCreateExt() is shown in Listing 4.2.

As can be seen, OSTaskCreateExt() requires nine arguments! The first four arguments (task, pdata, ptos, and prio) are exactly the same as in OSTaskCreate(), and they are located in the same order. I created the function this way to make it easier to migrate your code to use OSTaskCreateExt().

+   - **id** Establishes a unique identifier for the task being created. This argument has been added for future expansion and is otherwise unused by µC/OS-II. This identifier allows me to extend µC/OS-II beyond its limit of 64 tasks. For now, simply set the task's ID to the same value as the task's priority.
+   - **pbos** Is a pointer to the task's bottom-of-stack. This argument is used to perform stack checking.
+   - **stk_size** Specifies the size of the stack in number of elements. For example, if a stack entry is four bytes wide, then a stk_size of 1000 means that the stack has 4,000 bytes. Again, this argument is used for stack checking.
+   - **pext** Is a pointer to a user-supplied data area that can be used to extend the OS_TCB of the task. For example, you can add a name to a task (see Example #3 in Chapter 1), storage for the contents of floating-point registers (see Example #4 in Chapter 1) during a context switch, a port address to trigger an oscilloscope during a context switch, and more.
+   - **opt** Specifies options to OSTaskCreateExt(). This argument specifies whether stack checking is allowed, whether the stack will be cleared, and whether floating-point operations are performed by the task, among others. uCOS_II.H contains a list of available options (OS_TASK_OPT_STK_CHK, OS_TASK_OPT_STK_CLR,