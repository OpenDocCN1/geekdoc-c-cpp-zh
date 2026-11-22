(10) The output of the philosopher status is implemented as a `printf()` statement (see Figure 9.8). Note that the output occurs only from the context of the Table active object.

(11) Upon an assertion failure, the application is stopped and cleanly exits to Linux.

# 9.4 Sizing Event Queues and Event Pools

Event queues and event pools are the necessary burden you need to accept when you work within the event-driven paradigm. They are the price to pay for the convenience and speed of development.

The main problem with event queues and event pools is that they consume your precious memory. To minimize that memory, you need to size them appropriately. In this respect, event queues and pools are no different from execution stacks—these data structures all trade some memory for the convenience of programming.

The adequate sizing of event queues and event pools is especially important in QF applications because QF raises an assertion when an event queue overflows or an event pool runs out of events. QF treats both these situations as first-class bugs equally bad as overflowing the stack.

Note that the problem with sizing event queues and event pools is common to all active object-based frameworks, not specifically to QF. For instance, application frameworks that accompany design automation tools have this problem as well. However, the tools handle the problem behind the scenes by using massively oversized defaults. In fact, you should do exactly the same thing: Create oversized event queues and event pools in the early stages of development.

The minimization of memory consumed by event queues, event pools, and execution stacks is like shrink-wrapping your event-driven application. You should do it toward the end of application development because it stifles the flexibility you need in the earlier stages. Note that any change in processing time, interrupt load, or event production patterns can invalidate both your static analysis and the empirical measurements of queue and pool usage. However, that doesn’t mean that you shouldn’t care at all about event queues and event pools throughout the design and early implementation phase. To the contrary, understanding the general rules for sizing event