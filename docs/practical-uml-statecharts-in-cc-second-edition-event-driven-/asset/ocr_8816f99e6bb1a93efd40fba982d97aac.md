```
(6)    uint8_t nUsed;    /* number of events currently present in the queue */
(7)    #if (QF_TIMEEVT_CTR_SIZE == 0)
        QTimeEvtCtr tickCtr;    /* time event down-counter */
    #endif
    #ifdef QF_FSM_ACTIVE
(8)    #define QActive_ctor(me_, initial_) QHsm_ctor(me_, initial_)
    #else
(9)    #define QActive_ctor(me_, initial_) QFsm_ctor(me_, initial_)
    #endif
    #if (Q_PARAN_SIZE == 0)
(10)   void QActive_post(QActive *me, QSignal sig, QPar par);
(11)   void QActive_postISR(QActive *me, QSignal sig, QPar par);
    #else
(12)   void QActive_post(QActive *me, QSignal sig);
(13)   void QActive_postISR(QActive *me, QSignal sig);
    #endif
    #if (QF_TIMEEVT_CTR_SIZE == 0)
(14)   void QF_tick(void);    /* single-byte tick counter? */
(15)   #if (QF_TIMEEVT_CTR_SIZE == 1)
        #define QActive_arm(me_, tout_) ((me_)->tickCtr = (QTimeEvtCtr)(tout_))
(16)   #define QActive_disarm(me_) ((me_)->tickCtr = (QTimeEvtCtr)0)
(17)   #else /* multi-byte tick counter */
        void QActive_arm(QActive *me, QTimeEvtCtr tout);
(18)   void QActive_disarm(QActive *me);
    #endif /* (QF_TIMEEVT_CTR_SIZE == 1) */
    #endif /* QF_TIMEEVT_CTR_SIZE == 0 */
```

+   (1) By default (when the macro QF_FSM_ACTIVE is not defined), the QActive structure derives from the QHsm base structure, meaning that active objects are hierarchical state machines in QP-nano.

+   (2) However, when you define the macro QF_FSM_ACTIVE in qpn_port.h, the QActive structure derives from the QFsm base structure. In this case, active objects are traditional “flat” state machines.

+   (3) Active object remembers its unique priority, which in QP-nano is the index into the QF_active[] array. Priority numbering in QP-nano is identical as in full-version QP. The lowest possible task priority is 1 and higher-priority values correspond to higher-urgency active objects. The maximum allowed active object priority is determined by the macro QF_MAX_ACTIVE, which in QP-nano cannot exceed 8. Priority level zero is reserved for the idle loop.

+   (4,5) These are the head and tail indices for the event queue buffer.