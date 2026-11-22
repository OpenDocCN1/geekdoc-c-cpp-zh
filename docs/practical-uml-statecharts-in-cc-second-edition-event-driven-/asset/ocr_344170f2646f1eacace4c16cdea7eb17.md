a time. In addition, the frontEvt pointer serves as a queue status indicator, whereas the NULL value of frontEvt indicates that the queue is empty. The indices head, tail, and end are relative to the ring pointer. Events are always extracted from the buffer at the tail index. New events are typically inserted at the head index. Inserting events at the head and extracting from the tail corresponds to FIFO queuing (the postFIFO() operation). QEQueue also allows inserting new events at the tail, which corresponds to LIFO queuing (the postLIFO() operation). Either way, the tail always decrements when the event is extracted, as does the head index when an event is inserted. The index 0 limits the range of the head and tail indices that must “wrap around” to end once they reach 0. The effect is a counterclockwise movement of the indices around the ring buffer, as indicated by the arrow in Figure 7.9. Other data members of the QEQueue structure include the current number of free events in the buffer (nFree) and the minimum number of free events ever present in the buffer (nMin). The nMin member tracks the worst-case queue utilization (the low-watermark of free events in the queue), which provides a valuable data point for fine-tuning the ring buffer size.

Listing 7.22 shows the declaration of the QEQueue structure. The QEQueueCtr data type determines the dynamic range of the queue indices and counters. It is typedef'ed to uint8_t, uint16_t, or uint32_t, depending on the macro QF_EQUEUE_CTR_SIZE. You can define the macro QF_EQUEUE_CTR_SIZE in the QF port file qf_port.h in the correct port directory. If the macro is not defined, the default size of 1 byte is assumed, which results in QEQueueCtr data type being typedef'ed to uint8_t (up to 255 events in the ring buffer).

```
**Listing 7.22 QEQueue structure (file <qp>\\qpc\\include\\qequeue.h)**

```c
#ifndef QF_EQUEUE_CTR_SIZE
#define QF_EQUEUE_CTR_SIZE 1
#endif
#if (QF_EQUEUE_CTR_SIZE == 1)
typedef uint8_t QF_EQueueCtr;
#elif (QF_EQUEUE_CTR_SIZE == 2)
typedef uint16_t QF_EQueueCtr;
#elif (QF_EQUEUE_CTR_SIZE == 4)
typedef uint32_t QF_EQueueCtr;
#else
#error "QF_EQUEUE_CTR_SIZE defined incorrectly, expected 1, 2, or 4"
#endif
```
```