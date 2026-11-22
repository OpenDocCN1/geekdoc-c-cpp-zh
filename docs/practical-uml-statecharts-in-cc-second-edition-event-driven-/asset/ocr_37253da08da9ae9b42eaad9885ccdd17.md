block indefinitely), to name just a few. In exchange, the native QF event queue implementation is small and probably faster than any full-blown message queue of an RTOS.

The other, simpler variant of the native QF event queue is a generic “raw” thread-safe queue not capable of blocking but useful for thread-safe event delivery from active objects to other parts of the system that lie outside the framework, such as ISRs or device drivers. I explain the “raw” queue in Section 7.8.4.

# 7.8.1 The QEQueue Structure

The QEQueue structure is used in both variants of the native QF event queues. Figure 7.8 shows the relationships between the various elements of the QEQueue structure and the ring buffer managed by the event queue. The available queue storage consists of the external, user-allocated ring buffer plus an extra location frontEvt inside the QEQueue structure. The QEQueue event queue holds only pointers to events (QEvent *), not the actual event instances.

![](bbox=[0.125, 0.481, 0.885, 0.731])

Figure 7.9: The relationship between the elements of the QEQueue structure and the ring buffer.

As indicated by the dashed lines in Figure 7.9, all outgoing events must pass through the frontEvt data member. This extra location outside the ring buffer optimizes queue operation by allowing it to frequently bypass, the buffering because very often queues alternate between empty and nonempty states with just one event present in the queue at