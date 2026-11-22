```
    me->thread,
        me->thread,                                /* uC/OS-II task priority   */
        (OS_STK *)stkto,                           /*   id                     */
        stkbase/(sizeof(OS_STK)),                  /* # bytes                  */
        (void *)0,                                 /* size of the stack in OS_STK units */
        (INT16U)0,                                 /* prio                     */
        (INT16U)(TASK_OPT_STK_CLR)                 /* opt                      */
    );
(19)    QASSERT(err == OS_NO_ERR);             /* uC/OS-II task created    */
        }
/* QActive_stop(QActive *me) {                */
    void QActive_stop(QActive *me) {
        INT8U err;
(20)        ({QActive *me)->running = (uint8_t)0;   /* stop the thread loop   */
(21)        OSQDel((({QActive *me)->data)->eQueue, OS_DEL_ALWAYS, &err)); /*cleanup queue */
(22)        QASSERT(err == OS_NO_ERR);         /* uC/OS-II queue deleted   */
    }
/* QActive_postFIFO(QActive *me, QEvent const *e) { */
(23)    void QActive_postFIFO(QActive *me, QEvent const *e) {
(24)        QF_INT_LOCK_KEY;
(25)        QF_INT_LOCK();
(26)            if (e->dynamic_) {
(27)                ++((QEvent *)e)->dynamic_;
(28)                QF_INT_UNLOCK();
(29)                QALLEGE(OSQPost((OS_EVENT *)me->eQueue, (void *)e) == OS_NO_ERR);
        }
/* QActive_postLIFO(QActive *me, QEvent const *e) { */
    void QActive_postLIFO(QActive *me, QEvent const *e) {
        QF_INT_LOCK_KEY;
        QF_INT_LOCK();
        if (e->dynamic_) {
            ++((QEvent *)e)->dynamic_;
        }
        QF_INT_UNLOCK();
(29)    QALLEGE(OSQPostFront((OS_EVENT *)me->eQueue, (void *)e) == OS_NO_ERR);
    }
/* QActive_get(QActive *me) { */
    QEvent const *QActive_get(QActive *me) {
        INT8U err;
(30)        QEvent const *e = (QEvent *)OSQPend((OS_EVENT *)me->eQueue, 0, &err);
(31)        QASSERT(err == OS_NO_ERR);
        return e;
    }
```

+   1. The function QF_init() initializes the framework. In the case of QF port to \uC/OS-II, the function must initialize the underlying RTOS by the \uC/OS-II call OSInit ().

+   2. The function QF_run() transfers control to the framework to run the application. In the case of QF port to \uC/OS-II, the function starts multitasking by the \uC/OS-II call OSStart ().