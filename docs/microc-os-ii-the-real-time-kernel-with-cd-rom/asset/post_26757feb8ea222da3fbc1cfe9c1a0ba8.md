
An OS_TCB is initialized by the function OS_TCBInit() (see Listing 3.6) when a task is created.
OS_TCBInit() is called by either OSTaskCreate() or OSTaskCreateExt() (see Chapter 4, "Task Management"). OS_TCBInit() receives seven arguments:

- prio is the task priority.
- ptos is a pointer to the top of stack after the stack frame has been built by OSTaskStkInit() (described in Chapter 13, “Porting μC/OS-II”) and is stored in the .OSTCBStkPtr field of the OS_TCB.
- pbos is a pointer to the stack bottom and is stored in the .OSTCBStkBottom field of the OS_TCB.
- id is the task identifier and is saved in the .OSTCBId field.
- stk_size is the total size of the stack and is saved in the .OSTCBStkSize field of the OS_TCB.
- pext is the value to place in the .OSTCBExtPtr field of the OS_TCB.
- opt are the OS_TCB options and are saved in the .OSTCBOpt field.

### Listing 3.6 OS_TCBInit().

```
INT8U OS_TCBInit (INT8U prio, OS_STK *ptos, OS_STK *pbos, INT16U id,
    INT32U stk_size, void *pext, INT16U opt)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_TCB *ptcb;

    OS_ENTER_CRITICAL();
    ptcb = OSTCBFreeList;                            (1)
    if (ptcb != (OS_TCB *)0) {                       (2)
        OSTCBFreeList                                =
        ptcb->OSTCBNext;
        OS_EXIT_CRITICAL();
        ptcb->OSTCBStkPtr                            = ptos;                    (3)
        ptcb->OSTCBPrio                              = (INT8U)prio;
        ptcb->OSTCBStat                              = OS_STAT_RDY;
        ptcb->OSTCBDly                               = 0;

#if OS_TASK_CREATE_EXT_EN > 0
        ptcb->OSTCBExtPtr                            = pext;                    (4)
        ptcb->OSTCBStkSize                           = stk_size;
        ptcb->OSTCBStkBottom                         = pbos;
        ptcb->OSTCBOpt                               = opt;
        ptcb->OSTCBId                                = id;
#else
        pext                                         = pext;
        stk_size                                     = stk_size;
        pbos                                         = pbos;
        opt                                          = opt;
        id                                           = id;
#endif
#if OS_TASK_DEL_EN > 0
    ptcb->OSTCBDelReq = OS_NO_ERR; (5)
#endif

    ptcb->OSTCBY = prio >> 3; (6)
    ptcb->OSTCBBitY = OSMapTbl[ptcb->OSTCBY];
    ptcb->OSTCBX = prio & 0x07;
    ptcb->OSTCBBitX = OSMapTbl[ptcb->OSTCBX];

#if OS_EVENT_EN > 0
    ptcb->OSTCBEventPtr = (OS_EVENT *)0; (7)
#endif

#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0) && (OS_TASK_DEL_EN > 0)
    ptcb->OSTCBFlagNode = (OS_FLAG_NODE *)0; (8)
#endif

#if OS_MBOX_EN || (OS_Q_EN && (OS_MAX_QS >= 2))
    ptcb->OSTCBMsg = (void *)0;
#endif

#if OS_VERSION >= 204
    OSTCBInitHook(ptcb); (9)
#endif

    OSTaskCreateHook(ptcb); (10)

    OS_ENTER_CRITICAL(); (11)
    OSTCBPrioTbl[prio] = ptcb; (12)
    ptcb->OSTCBNext = OSTCBList;
    ptcb->OSTCBPrev = (OS_TCB *)0;
    if (OSTCBList != (OS_TCB *)0) {
        OSTCBList->OSTCBPrev = ptcb;
    }
    OSTCBList = ptcb;
    OSRdyGrp |= ptcb->OSTCBBitY; (13)
    OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR); (14)
}
OS_EXIT_CRITICAL();
return (OS_NO_MORE_TCB);
}
```

- L3.6(1) OS_TCBInit() first tries to obtain an OS_TCB from the OS_TCB pool.
- L3.6(2)
- L3.6(3) If the pool contains a free OS_TCB, it is initialized. Note that after an OS_TCB is allocated, OS_TCBInit() can re-enable interrupts because at this point the creator of the task owns the OS_TCB and it cannot be corrupted by another concurrent task creation. OS_TCBInit() can thus proceed to initialize some of the OS_TCB fields with interrupts enabled.
- L3.6(4) If you enabled code generation for OSTaskCreateExt() (OS_TASK_CREATE_EXT_EN is set to 1 in OS_CFG.H) then additional fields in OS_TCB are filled in.
- L3.6(5) The presence of the flag .OSTCBDelReq in OS_TCB depends on whether OS_TASK_DEL_EN has been enabled (see OS_CFG.H). In other words, if you never intend to delete tasks, you can save yourself the storage area of a BOOLEAN in every single OS_TCB.
- L3.6(6) In order to save a bit of processing time during scheduling, OS_TCBInit() precalculates some fields. I decided to exchange execution time in favor of data space storage.
- L3.6(7) If you don't intend to use any semaphores, mutexes, message mailboxes, and message queues in your application, then the field .OSTCBEventPtr in the OS_TCB is not be present.
- L3.6(8) If you enabled event flags (i.e., you set OS_FLAGS_EN to 1 in OS_CFG.H), then the pointer to an event flag node is initialized to point to nothing because the task is not waiting for an event flag, it's only being created.
- L3.6(9) In uC/OS-II V2.04, I added a call to a function that can be defined in the processor's port file — OSTCBInitHook(). This function allows you to add extensions to the OS_TCB. For example, you could initialize and store the contents of floating-point registers, MMU registers, or anything else that can be associated with a task. However, you typically store this additional information in memory that is allocated by your application. Note that interrupts are enabled when OS_TCBInit() calls OSTCBInitHook().
- L3.6(10) OS_TCBInit() then calls OSTaskCreateHook(), which is a user-specified function that allows you to extend the functionality of OSTaskCreate() or OSTaskCreateExt(). OSTaskCreateHook() can be declared either in OS_CPU.C (if OS_CPU_HOOKS_EN is set to 1) or elsewhere (if OS_CPU_HOOKS_EN is set to 0). Note that interrupts are enabled when OS_TCBInit() calls OSTaskCreateHook(). You should note that I could have called only one of the two hook functions: OSTCBInitHook() or OSTaskCreateHook(). The reason there are two functions is to allow you to group (i.e., encapsulate) items that are tied with the OS_TCB in OSTCBInitHook() and other task-related initialization in OSTaskCreateHook().
- L3.6(11)
- L3.6(12) OS_TCBInit() disables interrupts when it needs to insert the OS_TCB into the doubly linked list of tasks that have been created. The list starts at OSTCBList, and the OS_TCB of a new task is always inserted at the beginning of the list.
- L3.6(13)
- L3.6(14) Finally, the task is made ready to run, and OS_TCBInit() returns to its caller [OSTaskCreate() or OSTaskCreateExt()] with a code indicating that an OS_TCB has been allocated and initialized.

## 3.04 Ready List

Each task is assigned a unique priority level between 0 and OS_LOWEST_PRIO, inclusive (see OS_CFG.H). Task priority OS_LOWEST_PRIO is always assigned to the idle task when µC/OS-II is initialized. Note that OS_MAX_TASKS and OS_LOWEST_PRIO are unrelated. You can have only 10 tasks in an application while still having 32 priority levels (if you set OS_LOWEST_PRIO to 31).

Each task that is ready to run is placed in a ready list consisting of two variables, OSRdyGrp and OSRdyTbl[]. Task priorities are grouped (eight tasks per group) in OSRdyGrp. Each bit in OSRdyGrp indicates when a task in a group is ready to run. When a task is ready to run, it also sets its corresponding bit in the ready table, OSRdyTbl[]. The relationship between OSRdyGrp and OSRdyTbl[] is shown in Figure 3.4 and is given by the following rules:

- Bit 0 in OSRdyGrp is 1 when any bit in OSRdyTbl[0] is 1.
- Bit 1 in OSRdyGrp is 1 when any bit in OSRdyTbl[1] is 1.
- Bit 2 in OSRdyGrp is 1 when any bit in OSRdyTbl[2] is 1.
- Bit 3 in OSRdyGrp is 1 when any bit in OSRdyTbl[3] is 1.
- Bit 4 in OSRdyGrp is 1 when any bit in OSRdyTbl[4] is 1.
- Bit 5 in OSRdyGrp is 1 when any bit in OSRdyTbl[5] is 1.
- Bit 6 in OSRdyGrp is 1 when any bit in OSRdyTbl[6] is 1.
- Bit 7 in OSRdyGrp is 1 when any bit in OSRdyTbl[7] is 1.

The size of OSRdyTbl[] depends on OS_LOWEST_PRIO (see uCOS_II.H). This feature allows you to reduce the amount of RAM (data space) needed by µC/OS-II when your application requires few task priorities.

To determine which priority (and thus which task) will run next, the scheduler in µC/OS-II determines the lowest priority number that has its bit set in OSRdyTbl[].

The code in Listing 3.7 is used to place a task in the ready list. prio is the task’s priority.

### Listing 3.7 Making a task ready to run.

```
OSRdyGrp    |= OSMapTbl[prio >> 3];
OSRdyTbl[prio >> 3] |= OSMapTbl[prio & 0x07];
```

As you can see from Figure 3.4, the lower three bits of the task’s priority are used to determine the bit position in OSRdyTbl[], and the next three most significant bits are used to determine the index into OSRdyTbl[]. Note that OSMapTbl[] (see OS_CORE.C) is in ROM and is used to equate an index from 0 to 7 to a bit mask, as shown in Table 3.2.
