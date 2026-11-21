# Listing 6.7 Making a task ready to run.

```
INT8U OS_EventTaskRdy (OS_EVENT *pevent, void *msg, INT8U msk)
{
    OS_TCB *ptcb;
    INT8U x;
    INT8U y;
    INT8U bitx;
    INT8U bity;
    INT8U prio;

    y = OSUnMapTbl[pevent->OSEventGrp];
    bity = OSMapTbl[y];
    x = OSUnMapTbl[pevent->OSEventTbl[y]];
    bitx = OSMapTbl[x];
    prio = (INT8U)((y << 3) + x);
    if ((pevent->OSEventTbl[y] &= ~bitx) == 0x00) {
        pevent->OSEventGrp &= ~bity;
    }

    ptcb = OSTCBPrioTbl[prio];
    ptcb->OSTCBDly = 0;
    ptcb->OSTCBEventPtr = (OS_EVENT *)0;

#if ((OS_Q_EN > 0) && (OS_MAX_QS > 0)) || (OS_MBOX_EN > 0)
    ptcb->OSTCBMsg = msg;
#else
    msg = msg;
#endif

    ptcb->OSTCBStat &= ~msk;
    if (ptcb->OSTCBStat == OS_STAT_RDY) {
        OSRdyGrp |= bity;
        OSRdyTbl[y] |= bitx;
    }

    return (prio);
}
```

L6.7(1) OS_EventTaskRdy() starts by determining the index into .OSEventTbl[] of the HPT, a number between 0 and OS_LOWEST_PRIO/8 + 1.

L6.7(2) Then the bit mask of the HPT in .OSEventGrp is obtained (see Table 6.1 for possible values).