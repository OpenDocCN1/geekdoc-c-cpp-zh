```
(10) uint8_t QTimeEvt_disarm(QTimeEvt *me);
(11) uint8_t QTimeEvt_rearm(QTimeEvt *me, QTimeEvtCtr nTicks);
(12) /* private helper function */
void QTimeEvt_arm(QTimeEvt *me, QActive *act, QTimeEvtCtr nTicks);
```

+   (1) The QTimeEvt structure derives from QEvent.

+   (2,3) The two pointers 'prev' and 'next' are used as links to chain the time events into a bidirectional list (see Figure 7.7).

+   (4) The active object pointer 'act' stores the recipient of the time event.

+   (5) The member 'ctr' is the internal down-counter decremented in every QF_tick() invocation (see the next section). The time event is posted when the down-counter reaches zero.

+   (6) The member 'interval' is used for the periodic time event (it is set to zero for the one-shot time event). The value of the interval is reloaded to the 'ctr' down-counter when the time event expires, so the time event keeps timing out periodically.

+   (7) Every time event must be initialized with the constructor QTimeEvt_ctor(). You should call the constructor exactly once for every time event object before arming the time event. The most important action performed in this function is assigning a signal to the time event. You can reuse the time event any number of times, but you should not change the signal. This is because a pointer to the time event might still be held in an event queue and changing the signal could lead to subtle and hard-to-find errors.

+   (8) The macro QTimeEvt_postIn() arms a time event 'me' to fire once in 'nTicks' clock ticks (a one-shot time event). The time event gets directly posted (using the FIFO policy) into the event queue of the active object 'act'. After posting, a one-shot time event gets automatically disarmed and can be reused for a one-shot or periodic timeout requests.

+   (9) The macro QTimeEvt_postEvery() arms a time event 'me' to fire periodically every 'nTicks' clock ticks (periodic time event). The time event gets directly posted (using the FIFO policy) into the event queue of the active object 'act'. After posting, the periodic time event gets automatically rearmed to fire again in the specified 'nTicks' clock ticks.