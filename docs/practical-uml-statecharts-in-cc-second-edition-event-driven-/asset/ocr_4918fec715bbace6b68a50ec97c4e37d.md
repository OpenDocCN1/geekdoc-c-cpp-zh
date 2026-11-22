bitmap might contain the information whether the thread uses a particular coprocessor. (Refer to Section 10.4.3.)

+   (9) In QK, the QActive data member thread is used to point to the thread local storage for that thread. (Refer to Section 10.4.2.)

+   (10) The QK kernel never blocks. The QK scheduler calls QActive_get_() only when it knows for sure that the event queue contains at least one event (see Listing 10.4(22)). Since this is certainty in this type of kernel, the QACTIVE_EQUEUE_WAIT_() macro (see Listing 7.24(2) in Chapter 7) asserts that the event queue is indeed not empty.

+   (11) The macro QACTIVE_EQUEUE_SIGNAL_() is called from QActive_postFIFO() or QActive_postLIFO() when an event is posted to an empty queue (see Listing 7.25(5) in Chapter 7). Note that the macro is invoked inside a critical section. (Also, because I know exactly the context in which the macro is used, I don't bother surrounding the macro body with the do { ... } while(0) loop.)

+   (12) The active object becomes ready to run, so its priority is inserted into the ready-set QK_readySet_.

+   (13) This if statement tests the QK interrupt nesting level because if the event posting occurs at the task level, the QK scheduler must be invoked to handle a potential synchronous preemption (see Section 10.2.3). The scheduler is not called from an interrupt, because a task certainly cannot preempt an interrupt.

+   (14) The QK scheduler is called via the macro QK_SCHEDULE_(), defined in lines (30) or (33), depending on the interrupt-locking policy used.

| NOTE |
| --- |
| The QK scheduler is always called from a critical section, that is, with interrupts locked. The scheduler might unlock interrupts internally, but always returns with interrupts locked. |

+   (15) The macro QACTIVE_EQUEUE_ONEMPTY_() is called from QActive_get_() when the queue is becoming empty (see Listing 7.24(12) in Chapter 7). This is exactly when the priority of the active object needs to be removed from the ready-set QK_readySet_ because the active object is no longer