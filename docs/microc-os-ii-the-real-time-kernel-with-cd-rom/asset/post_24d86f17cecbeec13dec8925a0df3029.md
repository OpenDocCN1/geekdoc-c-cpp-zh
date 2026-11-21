
- Call OSTaskStkChk() from a task by specifying the priority of the task you want to check. You can inquire about any task stack, not just the running task.

## Figure 4.2 Stack checking.

![](img/48effe1f78ef38c2e815fdb3029fd137_155_0.png)

- F4.2(1) In Figure 4.2, I assume that the stack grows from high memory to low memory (i.e., OS_STK_GROWTH is set to 1), but the following discussion applies equally well to a stack growing in the opposite direction. µC/OS-II determines stack growth by looking at the contents of the stack itself. Stack checking is performed on demand, as opposed to continuously.

- F4.2(2) To perform stack checking, µC/OS-II requires that the stack be filled with zeros when the task is created.

- F4.2(4) Also, µC/OS-II needs to know the location of the bottom-of-stack (BOS) and the size of the stack you assigned to the task. These two values are stored in the task's OS_TCB when the task is created but only if the task was created with OSTaskCreateExt().

- F4.2(5) OSTaskStkChk() computes the amount of free stack space by walking from the bottom of the stack and counting the number of zero-value entries on the stack until a nonzero value is found. Note that stack entries are checked using the data type of the stack (see OS_STK in OS_CPU.H). In other words, if a stack entry is 32-bits wide, the comparison for a zero value is done using 32 bits.

- F4.2(8) The amount of stack space used is obtained by subtracting the number of zero-value entries from the stack size you specified in OSTaskCreateExt(). OSTaskStkChk() actually places the number of bytes free and the number of bytes used in a data structure of type OS_STK_DATA (see uCOS_II.H).

- F4.2(7) Note that at any given time, the stack pointer for the task being checked might be pointing somewhere between the initial top-of-stack (TOS) and the deepest stack growth.

- F4.2(5) Also, every time you call OSTaskStkChk(), you may get a different value for the amount of free space on the stack until your task has reached its deepest growth.

You need to run the application long enough and under your worst-case conditions to get proper numbers. After OSTaskStkChk() provides you with the worst-case stack requirement, you can go back and set the final size of your stack. You should accommodate system expansion, so make sure you allocate between 10 and 100 percent more stack than what OSTaskStkChk() reports. What you should get from stack checking is a ballpark figure; you are not looking for an exact stack usage.

The code for OSTaskStkChk() is shown in Listing 4.9. The data structure OS_STK_DATA (see uCOS_II.H) is used to hold information about the task stack. I decided to use a data structure for two reasons. First, I consider OSTaskStkChk() to be a query-type function, and I wanted to have all query functions work the same way — return data about the query in a data structure. Second, passing data in a data structure is efficient and allows me to add additional fields in the future without changing the application programming interface (API) of OSTaskStkChk(). For now, OS_STK_DATA only contains two fields: OSFree and OSUsed. As you can see, you invoke OSTaskStkChk() by specifying the priority of the task on which you want to perform stack checking.

## Listing 4.9 Stack-checking function.

```
INT8U OSTaskStkChk (INT8U prio, OS_STK_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

    OS_TCB    *ptcb;
    OS_STK    *pchk;
    INT32U    free;
    INT32U    size;

#if OS_ARG_CHK_EN > 0
    if (prio > OS_LOWEST_PRIO && prio != OS_PRIO_SELF) {   (1)
        return (OS_PRIO_INVALID);
    }
#endif

    pdata->OSFree = 0;
    pdata->OSUsed = 0;
    OS_ENTER_CRITICAL();
    if (prio == OS_PRIO_SELF) {                            (2)
        prio = OSTCBCur->OSTCBPrio;
    }

    ptcb = OSTCBPrioTbl[prio];
    if (ptcb == (OS_TCB *)0) {                             (3)
        OS_EXIT_CRITICAL();
        return (OS_TASK_NOT_EXIST);
    }
    if ((ptcb->OSTCBOpt & OS_TASK_OPT_STK_CHK) == 0) {    (4)
        OS_EXIT_CRITICAL();
        return (OS_TASK_OPT_ERR);
    }
    free = 0;                                            (5)
    size = ptcb->OSTCBStkSize;
    pchk = ptcb->OSTCBStkBottom;
    OS_EXIT_CRITICAL();
#if OS_STK_GROWTH == 1
    while (*pchk++ == (OS_STK)0) {
        free++;
    }
#else
    while (*pchk-- == (OS_STK)0) {
        free++;
    }
#endif
    pdata->OSFree = free * sizeof(OS_STK);               (6)
    pdata->OSUsed = (size - free) * sizeof(OS_STK);
    return (OS_NO_ERR);
}
```

- L4.9(1) If OS_ARG_CHK_EN is set to 1 in OS_CFG.H, OSTaskStkChk() verifies that the priority is within a valid range.

- L4.9(2) If you specify OS_PRIO_SELF, the function assumes that you want to know the stack information about the current task.

- L4.9(3) Obviously, the task must exist. Simply checking for the presence of a non-NULL pointer in OSTCBPrioTbl[] ensures that the task exists.

- L4.9(4) To perform stack checking, you must have created the task using OSTaskCreateExt(), and you must have passed the option OS_TASK_OPT_STK_CHK. If you called OSTaskStkChk() from a task that was created by OSTaskCreate() [instead of OSTaskCreateExt()], then the opt argument [passed to OS_TCBInit()] would have been 0, and the test would fail.

- L4.9(5) If all of the proper conditions are met, OSTaskStkChk() computes the free stack space as described above by walking from the bottom of stack until a nonzero stack entry is encountered.

- L4.9(6) Finally, the information that is stored in OS_STK_DATA is computed. Note that the function computes the actual number of bytes free and the number of bytes used on the stack as opposed to the number of elements. Obviously, the actual stack size (in bytes) can be obtained by adding these two values.

## 4.04 Deleting a Task, OSTaskDel()

Sometimes it is necessary to delete a task. Deleting a task means that the task is returned to the dormant state (see Section 3.02, “Task States”) and does not mean that the code for the task is actually “deleted.” The task code is simply no longer scheduled by µC/OS-II. You delete a task by calling OSTaskDel() (Listing 4.10).

## Listing 4.10 Task delete.

```c
INT8U OSTaskDel (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

#if OS_EVENT_EN > 0
    OS_EVENT  *pevent;
#endif

#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0)
    OS_FLAG_NODE *pnode;
#endif

    OS_TCB    *ptcb;
    BOOLEAN   self;

if (OSIntNesting > 0) {                                 (1)
    return (OS_TASK_DEL_ISR);
}

#if OS_ARG_CHK_EN > 0
    if (prio == OS_IDLE_PRIO) {                         (2)
        return (OS_TASK_DEL_IDLE);
    }

    if (prio >= OS_LOWEST_PRIO && prio != OS_PRIO_SELF) { (3)
        return (OS_PRIO_INVALID);
    }
#endif

    OS_ENTER_CRITICAL();
    if (prio == OS_PRIO_SELF) {                         (4)
        prio = OSTCBCur->OSTCBPrio;
    }
    ptcb = OSTCBPrioTbl[prio];
    if (ptcb != (OS_TCB *)0) {
        if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
            OSRdyGrp &= ~ptcb->OSTCBBitY;
        }
    }
#if OS_EVENT_EN > 0
    pevent = ptcb->OSTCBEventPtr;
    if (pevent != (OS_EVENT *)0) {
        if ((pevent->OSEventTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0) {
            pevent->OSEventGrp &= ~ptcb->OSTCBBitY;
        }
    }
#endif
#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0)
    pnode = ptcb->OSTCBFlagNode;
    if (pnode != (OS_FLAG_NODE *)0) {
        OS_FlagUnlink(pnode);
    }
#endif
    ptcb->OSTCBDly = 0;
    ptcb->OSTCBStat = OS_STAT_RDY;
    if (OSLockNesting < 255) {
        OSLockNesting++;
    }
    OS_EXIT_CRITICAL();
    OS_Dummy();
    OS_ENTER_CRITICAL();
    if (OSLockNesting > 0) {
        OSLockNesting--;
    }
    OSTaskDelHook(ptcb);
    OSTCtr--;
    OSTCBPrioTbl[prio] = (OS_TCB *)0;
    if (ptcb->OSTCBPrev == (OS_TCB *)0) {
        ptcb->OSTCBNext->OSTCBPrev = (OS_TCB *)0;
        OSTCBList = ptcb->OSTCBNext;
    } else {
```
