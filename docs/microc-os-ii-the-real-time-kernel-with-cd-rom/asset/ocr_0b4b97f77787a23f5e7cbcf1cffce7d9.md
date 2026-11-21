An OS_TCB is initialized by the function OS_TCBInit() (see Listing 3.6) when a task is created.
OS_TCBInit() is called by either OSTaskCreate() or OSTaskCreateExt() (see Chapter 4,"Task Man-
agement"). OS_TCBInit() receives seven arguments:
prio
is the task priority.
ptos
is a pointer to the top of stack after the stack frame has been built by OSTaskStkInit()
(described in Chapter 13, “Porting μC/OS-II”) and is stored in the .OSTCBStkPtr
field of the OS_TCB.
pbos
is a pointer to the stack bottom and is stored in the .OSTCBStkBottom field of the
OS_TCB.
id
is the task identifier and is saved in the .OSTCBId field.
stk_size
is the total size of the stack and is saved in the .OSTCBStkSize field of the OS_TCB.
pext
is the value to place in the .OSTCBExtPtr field of the OS_TCB.
opt
are the OS_TCB options and are saved in the .OSTCBOpt field.

# Listing 3.6 OS_TCBInit().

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
}
```