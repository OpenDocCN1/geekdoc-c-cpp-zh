# Listing 7.17 QF_publish() function
(file <qp>/qpc/qf/source/qf_pspub.c)

```
(1) void QF_publish(QEvent const *e) {
    QF_INT_LOCK_KEY();
    /* make sure that the published signal is within the configured range */
(2)     Q_REQUIRE(e->sig < QF_maxSignal_);
    QF_INT_LOCK();
    if (e->dynamic == (uint8_t)0) {    /* is it a dynamic event? */
        /*lint -e173 */            /* Attempt to cast away const */
        ++((QEvent *)e)->dynamic_;   /* increment reference counter, NOTE01 */
(3)     }
    QF_INT_UNLOCK();
(4)     if (QF_MAX_ACTIVE <= 8) {
(5)         uint8_t tmp = QF_subscrList_->e.sig.bits[0];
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
            tmp = QF_subscrList_->e.sig.bits[i];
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
#endif
(15)    QF_gc();    /* run the garbage collector, see NOTE01 */
}
```