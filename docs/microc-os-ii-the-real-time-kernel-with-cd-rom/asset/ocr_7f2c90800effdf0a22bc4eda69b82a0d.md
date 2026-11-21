# Listing 8.4 Waiting for a mutex. (Continued)

```
pip = (INT8U)(pevent->OSEventCnt >> 8);
mprio = (INT8U)(pevent->OSEventCnt & OS_MUTEX_KEEP_LOWER_8);
ptcb = (OS_TCB *)(pevent->OSEventPtr);

if (ptcb->OSTCBPrio != pip && mprio > OSTCBCur->OSTCBPrio) {
    if ((OSRdyTbl[ptcb->OSTCBY] & ptcb->OSTCBBitX) != 0x00) {

    if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
        OSRdyGrp &= ~ptcb->OSTCBBitY;
    }

    rdy = TRUE;
    } else {
    rdy = FALSE;
    }

    ptcb->OSTCBPrio = pip;
    ptcb->OSTCBY = ptcb->OSTCBPrio >> 3;
    ptcb->OSTCBBitY = OSMapTbl[ptcb->OSTCBY];
    ptcb->OSTCBX = ptcb->OSTCBPrio & 0x07;
    ptcb->OSTCBBitX = OSMapTbl[ptcb->OSTCBX];
    if (rdy == TRUE) {
        OSRdyGrp |= ptcb->OSTCBBitY;
        OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
    }

    OSTCBPrioTbl[pip] = (OS_TCB *)ptcb;
}

OSTCBCur->OSTCBStat |= OS_STAT_MUTEX;
OSTCBCur->OSTCBDly = timeout;
OS_EventTaskWait(pevent);
OS_EXIT_CRITICAL();
OS_Sched();
OS_ENTER_CRITICAL();
if (OSTCBCur->OSTCBStat & OS_STAT_MUTEX) {
    OS_EventTO(pevent);
    OS_EXIT_CRITICAL();
    *err = OS_TIMEOUT;
    return;
}

OSTCBCur->OSTCBEventPtr = (OS_EVENT *)0;
OS_EXIT_CRITICAL();
*err = OS_NO_ERR;
}
```

L.8.4(1) Like all μC/OS-II pend calls, OSMutexPend() cannot be called from an ISR, and thus OSMutexPend() checks for this condition first.