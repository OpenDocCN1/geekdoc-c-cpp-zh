
![](img/7492738fd56bd2632c3f3134e0cf0873_378_0.png)

## Figure 7.5: Signal to Subscriber-List lookup table QF_subscrList_[ ].

The actual size of the QSubscriberList bitmask is determined by the macro QF_MAX_ACTIVE, which specifies the maximum active objects in the system (the current range of QF_MAX_ACTIVE is 1..63). Subscriber list type QSubscriberList is typedef'ed in Listing 7.14.

### Listing 7.14 QF_psInit() (file <qp>\qpc\init\qf.h)

```
typedef struct QSubscriberListTag {
    uint8_t bits[((QF_MAX_ACTIVE - 1) / 8) + 1];
} QSubscriberList;
```

To reduce the memory taken by the subscriber lookup table, you have options to reduce the number of published signals and reduce the number of potential subscribers QF_MAX_ACTIVE. Typically, however, the table is quite small. For example, the table for a complete real-life GPS receiver application with 50 different signals and up to eight active objects costs 50 bytes of RAM.

> **NOTE**
>
> Not all signals in the system are published. To conserve memory, you can enumerate the published signals before other nonpublished signals and thus arrive at a lower limit for the number of published signals.

Before you can publish any event, you need to initialize the subscriber lookup table by calling the function QF_psInit(), which is shown in Listing 7.15. This function simply initializes the pointer to the lookup table QF_subscrList_ and the number of published signals QF_maxSignal.

### Listing 7.15 QF_psInit() (file <qp>/qp/qf/source/qf_psini.c)

```
QSubscriberList *QF_subscrList_;    /* initialized to zero per C-standard */
QSignal QF_maxSignal_;          /* initialized to zero per C-standard */

void QF_psInit(QSubscriberList *subscrSto, QSignal maxSignal) {
    QF_subscrList_ = subscrSto;
    QF_maxSignal_  = maxSignal;
}
```

Active objects subscribe to signals through QActive_subscribe(), shown in Listing 7.16.

### Listing 7.16 QActive_subscribe() function (file <qp>/qp/qf/source/qa_sub.c)

```
(1)   void QActive_subscribe(QActive const *me, QSignal sig) {
(2)       uint8_t p = me->prio;
        uint8_t i = Q_ROM_BYTE(QF_div8Lkup[p]);
        QF_INT_LOCK_KEY_;

(3)       Q_REQUIRE(((QSignal)Q_USER_SIG <= sig)
        && (sig < QF_maxSignal_)
        && (0 < (uint8_t)p) && (p <= (uint8_t)QF_MAX_ACTIVE)
        && (QF_active_[p] == me));
        QF_INT_LOCK_();

(4)       QF_subscrList_[sig].bits[i] |= Q_ROM_BYTE(QF_pwr2Lkup[p]);
        QF_INT_UNLOCK_();
    }
```

- (1) The function QActive_subscribe() subscribes a given active object 'me' to the event signal 'sig'.

- (2) The index 'i' represents the byte index into the multibyte QSubscrList bitmask (see Listing 7.14). The array QF_div8Lkup[] is a lookup table that stores the precomputed values of the following expression: QF_div8Lkup[p] = (p - 1) / 8, where 0 < p < 64. The QF_div8Lkup[] lookup table is defined in the file <qp>\qp\c\qf\source\qf_pwr2.c and occupies 64 bytes of ROM.

> **NOTE**
>
> Obviously, you don't want to use precious RAM for storing constant lookup tables. However, some compilers for Harvard architecture MCUs (e.g., GCC for AVR) cannot generate code for accessing data allocated in the program space (ROM), even though the compiler can allocate constants in ROM. The workaround for such compilers is to explicitly add assembly code to access data allocated in the program space. The macro Q_ROM_BYTE() retrieves a byte from the given ROM address. This macro is transparent (i.e., copies its argument) for compilers that can correctly access data in ROM.

- (3) This precondition asserts that the signal is in range and that the priority of the active object is in range as well. In addition, the assertion makes sure that the active object is known to the framework under the priority it claims (the active object becomes known to the framework through QActive_start(), which invokes QF_add()).

- (4) The bit corresponding to the active object's priority is set in the subscriber list within a critical section. The array QF_pwr2Lkup[] is a lookup table that stores the precomputed values of the following expression: QF_pwr2Lkup[p] = 1 << ((p - 1) % 8), where 0 < p < 64. The QF_pwr2Lkup[] lookup table is defined in the file <qp>\qp\c\qf\source\qf_pwr2.c and occupies 64 bytes of ROM.

I don't explicitly discuss the mirror function QActive_unsubscribe(), but it is virtually identical to QActive_subscribe() except that it clears the appropriate bit in the subscriber bitmask. Note that both QActive_subscribe() and QActive_unsubscribe() require an active object as the first parameter “me,” which means that only active objects are capable of subscribing or unsubscribing to events.

The QF real-time framework implements event publishing with the function QF_publish() shown in Listing 7.17. This function performs efficient “zero-copy” event multicasting. QF_publish() is designed to be callable from both the task level and the interrupt level.

### Listing 7.17 QF_publish() function
(file <qp>/qpc/qf/source/qf_pspub.c)

```
(1) void QF_publish(QEvent const *e) {
    QF_INT_LOCK_KEY_;
    /* make sure that the published signal is within the configured range */
(2)     Q_REQUIRE(e->sig < QF_maxSignal_);
    QF_INT_LOCK_();
    if (e->dynamic == (uint8_t)0) {    /* is it a dynamic event? */
        /*lint -e173 */            /* Attempt to cast away const */
        ++((QEvent *)e)->dynamic_;   /* increment reference counter, NOTE01 */
(3)     }
    QF_INT_UNLOCK_();
(4)     if (QF_MAX_ACTIVE <= 8) {
(5)         uint8_t tmp = QF_subscrList_[e->sig].bits[0];
(6)         while (tmp != (uint8_t)0) {
(7)             uint8_t p = Q_ROM_BYTE(QF_log2lookup[tmp]);
(8)             tmp &= Q_ROM_BYTE(QF_invPwr2lookup[tmp]); /* clear subscriber bit */
(9)             Q_ASSERT(QF_active_[p] != (QActive *)0); /* must be registered */
    /* internally asserts if the queue overflows */
(10)            QActive_postFIFO(QF_active_[p], e);
        }
(11)    } else {
(12)        uint8_t i = Q_DIM(QF_subscrList_[0].bits);
        do {    /* go through all bytes in the subscription list */
            uint8_t tmp;
            --i;
            tmp = QF_subscrList_[e->sig].bits[i];
            while (tmp != (uint8_t)0) {
                uint8_t p = Q_ROM_BYTE(QF_log2lookup[tmp]);
                tmp &= Q_ROM_BYTE(QF_invPwr2lookup[tmp]); /* clear subscriber bit */
(14)            p = (uint8_t)(p + (i << 3)); /* adjust the priority */
                Q_ASSERT(QF_active_[p] != (QActive *)0); /* must be registered */
    /* internally asserts if the queue overflows */
                QActive_postFIFO(QF_active_[p], e);
            }
        } while (i != (uint8_t)0);
    }
(15)    QF_gc();    /* run the garbage collector, see NOTE01 */
}
```

- (1) The function QF_publish() publishes a given event 'e' to all subscribers.

- (2) The precondition checks that the published signal is in initialized range (see Listing 7.15).

- (3) The reference counter of a dynamic event is incremented in a critical section. This protects the event from being prematurely recycled before it reaches all subscribers.

The QF_publish() function must ensure that the event is not recycled by a subscriber before all the subscribers receive the event. For example, consider the following scenario: A low-priority active object dynamically allocates an event with Q_NEW() and publishes it by calling QF_publish() in its own thread of execution. In the course of multicasting the event, QF_publish() posts the event to a high-priority active object, which immediately preempts the current thread and starts processing the event. After the RTC step, the high-priority active object calls the garbage collector (see Listing 7.8(3)). If QF_publish() did not increment the event counter in step 3, the counter would be only 1 because the event has only been posted once. The high-priority active object would recycle the event. After resuming the low-priority thread, the QF_publish() might want to keep posting the event to some other subscribers, but the event would be already recycled.

- (4) The conditional compilation is used to distinguish the simpler and faster case of single-byte QSubscrList (see Listing 7.14).

- (5) The entire subscriber bitmap is placed in a temporary byte.

- (6) The while loop runs over all 1 bits set in the subscriber bitmap until the bitmap becomes empty.

- (7) The log-base-2 lookup quickly determines the most significant 1 bit in the bitmap, which corresponds to the highest-priority subscriber. The structure of the lookup table QF_log2Lkup[tmp], where 0 < tmp <= 255, is shown in Figure 7.6. The QF_log2Lkup[] lookup table is defined in the file <qp>\qp\qf\source\qf_log2.c and occupies 256 bytes of ROM.

> **NOTE**
>
> To avoid priority inversions, the event is multicast starting from the highest-priority subscriber.
