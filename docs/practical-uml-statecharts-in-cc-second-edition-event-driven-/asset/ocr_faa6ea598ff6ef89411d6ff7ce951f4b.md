```
(24) typedef uint8_t QMutex; /* QK priority-ceiling mutex */
(25) QMutex QK_mutexLock(uint8_t prioCeiling);
(26) void QK_mutexUnlock(QMutex mutex);
/* QK scheduler and extended scheduler */
(27) #ifndef QK_INT_KEY_TYPE
(28) void QK_schedule(void);
(29) void QK_scheduleExt(void); /* QK extended scheduler */
(30) #define QK_SCHEDULE() QK_schedule()
(31) #else
(32) void QK_schedule(QK_INT_KEY_TYPE intLockKey);
(33) void QK_scheduleExt(QK_INT_KEY_TYPE intLockKey); /* extended scheduler */
#define QK_SCHEDULE() QK_schedule(intLockKey_)
#endif
#endif /* qk_h */
```

(1) The QK kernel uses the native QF event queue, so it needs to include the qqueue.h header file.

(2) The QK kernel uses the native QF memory pool, so it needs to include the qmpool.h header file.

(3) The QK kernel uses the native QF priority set, so it needs to include the qpset.h header file.

(4) The global variable QK_readySet_ is a priority set that maintains the global status of all active object event queues, as shown in Figure 10.5. QK_readySet_ is declared as volatile because it can change asynchronously in ISRs.

(5) The global variable QK_currPrio_ represents the global systemwide priority of the currently running task or interrupt. QK_currPrio_ is declared as volatile because it can change asynchronously in ISRs.

(6) The global variable QK_intNest_ represents the global systemwide interrupt nesting level. QK_intNest_ is declared as volatile because it can change asynchronously in ISRs.

(7) The QK kernel uses QEQueue as the event queue for active objects (see also Listing 7.7(8)).

(8) In QK, the QActive data member osObject is used as a bitmask of flags representing various properties of the thread. For example, a bit of osObject