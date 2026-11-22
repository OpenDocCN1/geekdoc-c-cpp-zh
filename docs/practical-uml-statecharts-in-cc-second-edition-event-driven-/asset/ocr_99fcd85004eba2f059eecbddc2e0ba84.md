of the bit number returned by the lookup (a number in the range 1.8) plus the index multiplied by 8, to account for the byte position in the bits[] array.

Inserting an element 'n_' into the set 'me_' is implemented as follows:

```
#define QPSet64_insert(me_, n_) do (\
(me_)->bits[QP_div8Lkup[n_]] |= QP_pwr2Lkup[n_]; \
(me_)->bytes |= QP_pwr2Lkup[QP_div8Lkup[n_] + 1]; \
) while(0)
```

Finally, here is the macro for removing an element 'n_' from the set 'me_':

```
#define QPSet64_remove(me_, n_) do (\
(me_)->bits[QP_div8Lkup[n_]] &= QP_invPwr2Lkup[n_]; \
if ((me_)->bits[QP_div8Lkup[n_]] == (uint8_t)0) (\
(me_)->bytes &= QP_invPwr2Lkup[QP_div8Lkup[n_] + 1]; \
) \
) while(0)
```

# 7.11 Native Cooperative “Vanilla” Kernel

QF contains a simple cooperative “vanilla” kernel, which works as I described in Section 6.3.7 in Chapter 6. The “vanilla” kernel is implemented in two files: the qvanilla.h header file located in <qp>/qp/include\ directory and the qvanilla.c source file found in <qp>/qp/qf\source\ directory.

The “vanilla” kernel operates by constantly polling all event queues of active objects in an endless loop. The kernel always selects the highest-priority active object ready to run, which is the highest-priority active object with a nonempty event queue (see Figure 6.8 in Chapter 6). The scheduler maintains the global status of all event queues in the application in the priority set called the QF_readySet_. As shown in Figure 7.12, QF_readySet_ represents a “ready-set” of all nonempty event queues in the system. For example, an element number ‘p’ is present in the ready-set if and only if the event queue of the active object with priority ‘p’ is nonempty. With this representation, posting an event to an empty queue with priority ‘p’ inserts the element number ‘p’ to the QF_readySet_ set. Conversely, retrieving the last event from the queue with priority ‘q’ removes the element number ‘q’ from the ready-set QF_readySet_.