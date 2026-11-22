# Listing 5.3 The Deferred Event sample code (file defer.c)

```
(1) #include "qp_port.h"
    #include "bsp.h"
    /*..........................................................................*/
    enum TServersSignals {                      /* the new request signal   */
        NEW_REQUEST_SIG = Q_USER_SIG,
        RECEIVED_SIG,           /* the request has been received */
        AUTHORIZED_SIG,         /* the request has been authorized */
        TERMINATE_SIG           /* terminate the application   */
    };
    /*..........................................................................*/
(2) typedef struct RequestEvtTag {            /* derive from QEvent   */
        QEvent super;
        uint8_t ref_num;        /* reference number of the request */
    } RequestEvt;
    /*..........................................................................*/
(3) typedef struct TServerTag {               /* Transaction Server active object */
(4)     QActive super;                    /* derive from QActive    */
(5)     QEQueue requestQueue;             /* native QF queue for deferred events */
(6)     QEvent const *requestQSto[3];     /* storage for the deferred queue buffer */
(7)     QTimeEvt receivedEvt;             /* private time event generator   */
(8)     QTimeEvt authorizedEvt;           /* private time event generator   */
    } TServer;
    /* the default ctor   */
    /* hierarchical state machine ... */
    void TServer_ctor(TServer *me);
    QState TServer_initial   (TServer *me, QEvent const *e);
    QState TServer_idle      (TServer *me, QEvent const *e);
    QState TServer_busy      (TServer *me, QEvent const *e);
    QState TServer_receiving (TServer *me, QEvent const *e);
    QState TServer_Authorizing(TServer *me, QEvent const *e);
    QState TServer_final     (TServer *me, QEvent const *e);
    /*..........................................................................*/
    /* the default ctor   */
    void TServer_ctor(TServer *me) {
        QActive_ctor((QActive *)me, &TServer_initial); /* StateHandler */
(9)     QEQueue_init(&me->requestQSto, Q_DIM(me->requestQSto));
        QTimeEvt_ctor(&me->receivedEvt, RECEIVED_SIG);
        QTimeEvt_ctor(&me->authorizedEvt, AUTHORIZED_SIG);
    } /* HSM definition.................................................... */
    QState TServer_initial(TServer *me, QEvent const *e) {
        (void)e;          /* suppress the compiler warning about unused parameter */
        return Q_TRAN(&TServer_idle);
    } /*..........................................................................*/
```