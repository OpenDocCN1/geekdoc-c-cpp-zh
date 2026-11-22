
/*........................................................................*/
QState Sensor_final(Sensor *me, QEvent const *e) {
    switch (e->sig) {
        case Q_ENTRY_SIG: {
            printf("final-ENTRY;\nBye!Bye!\n");
            BSP_exit(); /* terminate the application */
            return Q_HANDLED();
        }
    }
    return Q_SUPER(&QHsm_top);
}

/*........................................................................*/
QState Sensor_polling(Sensor *me, QEvent const *e) {
    switch (e->sig) {
        case Q_ENTRY_SIG: { /* periodic timeout every 1/2 second */
(7)        QTimeEvt_postEvery((QEvt *)me, (QActive *)me,
                             BSP_TICKS_PER_SEC/2);
            return Q_HANDLED();
        }
        case Q_EXIT_SIG: {
            QTimeEvt_disarm(&me->timeEvt);
            return Q_HANDLED();
        }
        case Q_INIT_SIG: {
            return Q_TRAN(&Sensor_processing);
        }
(8)    case TIMEOUT_SIG: {
            static const QEvent reminderEvt = { DATA_READY_SIG, 0 };
            ++me->pollCtr;
            printf("polling %3d\n", me->pollCtr);
            if ((me->pollCtr & 0x3) == 0) { /* modulo 4 */
(9)            QActive_postFIFO((QActive *)me, &reminderEvt);
            }
            return Q_HANDLED();
        }
        case TERMINATE_SIG: {
            return Q_TRAN(&Sensor_final);
        }
    }
    return Q_SUPER(&QHsm_top);
}

/*........................................................................*/
QState Sensor_processing(Sensor *me, QEvent const *e) {
    switch (e->sig) {
        case Q_INIT_SIG: {
            return Q_TRAN(&Sensor_idle);
        }
    }
    return Q_SUPER(&Sensor_polling);
}

/*..........................................................................*/
QState Sensor_idle(Sensor *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        printf("idle-ENTRY;\n");
        return Q_HANDLED();
        }
    case DATA_READY_SIG: {
        return Q_TRAN(&Sensor_busy);
        }
    }
    return Q_SUPER(&Sensor_processing);
}

/*..........................................................................*/
QState Sensor_busy(Sensor *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        printf("busy-ENTRY;\n");
        return Q_HANDLED();
        }
    case TIMEOUT_SIG: {
        ++me->procCtr;
        printf("processing %3d\n", me->procCtr);
        if ((me->procCtr & 0x1) == 0) { /* modulo 2 */
            return Q_TRAN(&Sensor_idle);
            }
        }
    return Q_HANDLED();
    }
    return Q_SUPER(&Sensor_processing);
}

- (1) The Reminder state pattern posts the reminder event to self. This operation involves event queuing and is not supported by the raw QEP event processor. The sample code uses the whole QP, which includes the QEP event processor and the QF real-time framework. QF provides event queuing as well as the time events, both of which are used in the sample code.

NOTE
Event queuing and event-driven timing services are available in virtually every event-driven infrastructure. For instance, Windows GUI applications can call the PostMessage() Win32 API to queue messages and the WM_TIMER message to receive the timer updates.

- (2) The invented reminder event signal (DATA_READY in this case) is enumerated just like all other signals in the system.

- (3) The Sensor state machine derives from the QF class QActive that combines an HSM, an event queue, and a thread of execution. The QActive class actually derives from QHsm, which means that Sensor also indirectly derives from QHsm (see Chapter 6 for more details).

- (4) The Sensor state machine declares its own private time event. Time events are managed by the QF real-time framework. Section 7.7 in Chapter 7 covers the QTimeEvt facility in detail.

- (5) The time event must be instantiated, at which time it gets permanently associated with the given signal (TIMEOUT_SIG in this case).

- (6) The topmost initial transition enters the “polling” state, which in turn enters the “idle” substate.

- (7) Upon entry to the “polling” state, the time event is armed for generating periodic TIMEOUT_SIG events twice per second.

NOTE
In QF, as in every other RTOS, the time unit is the “time tick.” The board support package (BSP) defines the constant BSP_TICKS_PER_SEC that ties the ticking rate to the second.

- (8) After being armed, the time event produces the TIMEOUT_SIG events at the programmed rate. Because neither the “idle” state nor the “processing” state handle the TIMEOUT_SIG signal, the signal is handled initially in the “polling” superstate.

- (9) At a lower rate (every fourth time, in this example), the “polling” state generates the reminder event (DATA_READY), which it posts to self. Event posting occurs by calling the QActive_postFIFO() function provided in the QF real-time framework.

- (10) The reminder event causes a transition from “idle” to “busy.”

- (11) The “busy” state overrides the TIMEOUT_SIG signal and after a few TIMEOUT events transitions back to “idle.” The cycle then repeats.

## 5.2.5 Consequences

Although conceptually very simple, the Reminder state pattern has profound consequences. It can address many more problems than illustrated in the example. You could use it as a “Swiss Army knife” to fix almost any problem in the state machine topology.

For example, you also can apply the Reminder idiom to eliminate troublesome completion transitions, which in the UML specification are transitions without an explicit trigger (they are triggered implicitly by completion events, a.k.a. anonymous events). The QEP event processor requires that all transitions have explicit triggers; therefore, the QEP does not support completion transitions. However, the Reminder pattern offers a workaround. You can invent an explicit trigger for every transition and post it to self. This approach actually gives you much better control over the behavior because you can explicitly specify the completion criteria.

Yet another important application of the Reminder pattern is to break up longer RTC steps into shorter ones. As explained in more detail in Chapter 6, long RTC steps exacerbate the responsiveness of a state machine and put more stress on event queues. The Reminder pattern can help you break up CPU-intensive processing (e.g., iteration) by inventing a stimulus for continuation in the same way that you stick a Post-It note to your computer monitor to remind you where you left off on some lengthy task when someone interrupts you. You can also invent event parameters to convey the context, which will allow the next step to pick up where the previous step left off (e.g., the index of the next iteration). The advantage of fragmenting lengthy processing in such a way is that other (perhaps more urgent) events can “sneak in,” allowing the state machine to handle them in a more timely way.

You have essentially two alternatives when implementing event posting: the first-in, first-out (FIFO) or the last-in, first-out (LIFO) policy, both of which are supported in the QF real-time framework (see Chapter 6). The FIFO policy is appropriate for breaking up longer RTC steps. You want to queue the Reminder event after other events that have potentially accumulated while the state machine was busy, to give the other events a chance to sneak in ahead of the Reminder. However, in other circumstances, you might want to process an uninterruptible sequence of posted events (such a sequence effectively forms an extended RTC step4). In this case, you need the LIFO policy because a reminder posted with that policy is guaranteed to be the next event to process and no other event can overtake it.

> NOTE
> You should always use the LIFO policy with great caution because it changes the order of events. In particular, if multiple events are posted with the LIFO policy to an event queue and no events are removed from the queue in the meantime, the order of these events in the queue will get reversed.

## 5.3 Deferred Event

### 5.3.1 Intent

Simplify state machines by modifying the sequencing of events.

### 5.3.2 Problem

One of the biggest challenges in designing reactive systems is that such systems must be prepared to handle every event at any time. However, sometimes an event arrives at a particularly inconvenient moment when the system is in the midst of some complex event sequence. In many cases, the nature of the event is such that it can be postponed (within limits) until the system is finished with the current sequence, at which time the event can be recalled and conveniently processed.

Consider, for example, the case of a server application that processes transactions (e.g., from ATM3 terminals). Once a transaction starts, it typically goes through a sequence of processing, which commences with receiving the data from a remote terminal followed by the authorization of the transaction. Unfortunately, new transaction requests to the server arrive at random times, so it is possible to get a
