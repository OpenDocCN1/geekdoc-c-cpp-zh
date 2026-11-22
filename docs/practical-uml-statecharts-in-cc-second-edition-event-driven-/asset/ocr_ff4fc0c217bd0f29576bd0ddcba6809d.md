```
(9) QF_timeEvtListHead_ = t->next;
(10) else {
(11) if (t->next != (QTimeEvt *)0) { /* not the last event? */
(12) t->next->prev = t->prev;
(13) t->prev->next = t->next;
(14) t->prev = (QTimeEvt *)0; /* mark the event disarmed */
(15) QF_INT_UNLOCK(); /* unlock interrupts before calling QF service */
(16) QF_ACTIVE_POSTFIFO((QActive *)0, (QEvent *)t);
(17) else
(18) static uint8_t volatile dummy;
(19) QF_INT_UNLOCK(); dummy = (uint8_t)0; /* execute a few instructions, see NOTE02 */
(20) QF_INT_LOCK(); /* lock interrupts again to advance the link */
(21) t = t->next;
(22) QF_INT_UNLOCK();
```

+   (1) Interrupts are locked before accessing the linked list of time events.

+   (2) The internal QF variable QF_timeEvtListHead_ holds the head of the linked list.

+   (3) The loop continues until the end of the linked list is reached (see Figure 7.7).

+   (4) The down-counter of each time event is decremented. When the counter reaches zero, the time event expires.

+   (5) The 'interval' member is nonzero only for a periodic time event.

+   (6) The down-counter of a periodic time event is simply reset to the interval value. The time event remains armed in the list.

+   (7) Otherwise the time event is a one-shot and must be disarmed by removing it from the list.

+   (8-13) These lines of code implement the standard algorithm of removing a link from a bidirectional list.