+   (4) The temporary variable ‘a’ (a pointer to active object) is declared static to save the stack space.

+   (5) The active object pointer is loaded from the ROM array QF_active[], which maps active object priorities to active object pointers.

+   (6) The time event of a given active object is running if the tick counter is nonzero.

+   (7) The tick counter is decremented and tested against zero. By reaching zero, the time event automatically disarms itself.

+   (8,9) QF_tick() posts the Q_TIMEOUT_SIG event to the active object that owns the counter by means of the QACTIVE_postISR() function. For that reason QF_tick() can be called only from the ISR context.

+   (10) The loop continues for all active object priorities above zero.

# 12.4 Event Queues in QP-nano

Each active object in QP-nano has its own event queue. The queue consists of one event located inside the QActive structure from which all active objects derive (see Section 12.3.4), plus a ring buffer of events that is allocated outside of the active object.

Figure 12.4 shows the data structures that QP-nano uses to manage event queues of active objects. The constant array QF_active[] stores the active object "control blocks," which are instances of the QActiveCB structure. Each QF_active[] element contains the pointer to the active object act, the pointer to the ring buffer queue, and the index of the last element of the ring buffer end. All these elements are initialized at compile time for each active object.

The QActive structure stores the event queue elements that are changing at runtime. The queue storage consists of the external, user-allocated ring buffer queue plus the current event evt stored inside the state machine (see Listing 12.11(4)). All events dispatched to the state machine must go through the "current event" evt data member, which is indicated as dashed lines in Figure 12.4. This extra location outside the ring buffer optimizes queue operation by frequently bypassing buffering, because in most cases queues alternate between empty and nonempty states with just one event present in the queue at a time.