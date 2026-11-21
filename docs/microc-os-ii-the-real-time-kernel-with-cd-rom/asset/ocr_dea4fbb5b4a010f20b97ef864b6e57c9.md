+   F3.11(1) Notice that the task control blocks (OS_TCBs) of OS_TaskIdle() and OS_TaskStat() are chained together in a doubly linked list.
+   F3.11(2) OSTCBList points to the beginning of this chain. When a task is created, it is always placed at the beginning of the list. In other words, OSTCBList always points to the OS_TCB of the last task created.
+   F3.11(3) Both ends of the doubly linked list point to NULL (i.e., 0).
+   F3.11(4) Because both tasks are ready to run, their corresponding bits in OSRdyTbl[] are set to 1. Also, because the bits of both tasks are on the same row in OSRdyTbl[], only one bit in OSRdyGrp is set to 1.

μC/OS-II also initializes five pools of free data structures, as shown in Figure 3.12. Each of these pools is a singly linked list and allows μC/OS-II to obtain and return an element from and to a pool quickly.

# Figure 3.12 Free pools.

![](bbox=[0.02, 0.36, 0.9, 0.77])

After OSInit() has been called, the OS_TCB pool contains OS_MAX_TASKS entries. The OS_EVENT pool contains OS_MAX_EVENTS entries, the OS_Q pool contains OS_MAX_QS entries, the OS_FLAG_GRP pool contains OS_MAX_FLAGS entries, and, finally, the OS_MEM pool contains OS_MAX_MEM_PART entries. Each of the free pools are NULL-pointer terminated to indicate the end. The pool is, of course, empty if any of the list pointers point to NULL. You define the size of these pools in OS_CFG.H.