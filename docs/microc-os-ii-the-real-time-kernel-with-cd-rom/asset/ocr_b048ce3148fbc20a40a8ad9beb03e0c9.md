# Listing 11.3 Waiting for a message to arrive at a queue. (Continued)

```
if (OSIntNesting > 0) {
    *err = OS_ERR_PEND_ISR;
    return ((void *)0);
}
#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {
    *err = OS_ERR_PEVENT_NULL;
    return ((void *)0);
}
if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
    *err = OS_ERR_EVENT_TYPE;
    return ((void *)0);
}
#endif
OS_ENTER_CRITICAL();
pq = (OS_Q *)pevent->OSEventPtr;
if (pq->OSQEntries > 0) {
    msg = *pq->OSQout++;
    pq->OSQEntries--;
    if (pq->OSQout == pq->OSQEnd) {
        pq->OSQout = pq->OSQStart;
    }
OS_EXIT_CRITICAL();
*err = OS_NO_ERR;
return (msg);
}
OSTCBCur->OSTCBStat |= OS_STAT_Q;
OSTCBCur->OSTCBDly = timeout;
OS_EventTaskWait(pevent);
OS_EXIT_CRITICAL();
OS_Sched();
OS_ENTER_CRITICAL();
msg = OSTCBCur->OSTCBMsg;
```