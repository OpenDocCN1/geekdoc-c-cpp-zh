+   L3.6(2)

+   L3.6(3) If the pool contains a free OS_TCB, it is initialized. Note that after an OS_TCB is allocated, OS_TCBInit() can re-enable interrupts because at this point the creator of the task owns the OS_TCB and it cannot be corrupted by another concurrent task creation. OS_TCBInit() can thus proceed to initialize some of the OS_TCB fields with interrupts enabled.

+   L3.6(4) If you enabled code generation for OSTaskCreateExt() (OS_TASK_CREATE_EXT_EN is set to 1 in OS_CFG.H) then additional fields in OS_TCB are filled in.

+   L3.6(5) The presence of the flag .OSTCBDelReq in OS_TCB depends on whether OS_TASK_DEL_EN has been enabled (see OS_CFG.H). In other words, if you never intend to delete tasks, you can save yourself the storage area of a BOOLEAN in every single OS_TCB.

+   L3.6(6) In order to save a bit of processing time during scheduling, OS_TCBInit() precalculates some fields. I decided to exchange execution time in favor of data space storage.

+   L3.6(7) If you don't intend to use any semaphores, mutexes, message mailboxes, and message queues in your application, then the field .OSTCBEventPtr in the OS_TCB is not be present.

+   L3.6(8) If you enabled event flags (i.e., you set OS_FLAGS_EN to 1 in OS_CFG.H), then the pointer to an event flag node is initialized to point to nothing because the task is not waiting for an event flag, it's only being created.

+   L3.6(9) In uC/OS-II V2.04, I added a call to a function that can be defined in the processor's port file — OSTCBInitHook(). This function allows you to add extensions to the OS_TCB. For example, you could initialize and store the contents of floating-point registers, MMU registers, or anything else that can be associated with a task. However, you typically store this additional information in memory that is allocated by your application. Note that interrupts are enabled when OS_TCBInit() calls OSTCBInitHook().

+   L3.6(10) OS_TCBInit() then calls OSTaskCreateHook(), which is a user-specified function that allows you to extend the functionality of OSTaskCreate() or OSTaskCreateExt(). OSTaskCreateHook() can be declared either in OS_CPU.C (if OS_CPU_HOOKS_EN is set to 1) or elsewhere (if OS_CPU_HOOKS_EN is set to 0). Note that interrupts are enabled when OS_TCBInit() calls OSTaskCreateHook(). You should note that I could have called only one of the two hook functions: OSTCBInitHook() or OSTaskCreateHook(). The reason there are two functions is to allow you to group (i.e., encapsulate) items that are tied with the OS_TCB in OSTCBInitHook() and other task-related initialization in OSTaskCreateHook().

+   L3.6(11)

+   L3.6(12) OS_TCBInit() disables interrupts when it needs to insert the OS_TCB into the doubly linked list of tasks that have been created. The list starts at OSTCBList, and the OS_TCB of a new task is always inserted at the beginning of the list.

+   L3.6(13)

+   L3.6(14) Finally, the task is made ready to run, and OS_TCBInit() returns to its caller [OSTaskCreate() or OSTaskCreateExt()] with a code indicating that an OS_TCB has been allocated and initialized.