
```
(9) case A_SIG: {
    printf("*specific-A:*");
    return Q_HANDLED();
    }
}
return Q_SUPER(&UltimateHook_generic); /* the superstate */
}
```

- (1) Every QEP application needs to include qep_port.h (see Section 4.8 in Chapter 4).
- (2) The structure UltimateHook derives from QHsm.
- (3) The UltimateHook declares the initial() pseudostate and three state-handler functions: generic(), specific(), and final().
- (4) The signals A through D are enumerated.
- (5) The transition-to-self in the "generic" state represents the reset idiom.
- (6) The transition to the explicit "final" state represents the terminate idiom.
- (7,8) The entry and exit actions in the "specific" state provide initialization and cleanup.
- (9) The internal transition A in the "specific" state overrides the same transition in the "generic" superstate.

One option of deploying the Ultimate Hook pattern is to organize the code into a library that intentionally does not contain the implementation of the UltimateHook_specific() state-handler function. Clients would then have to provide their own implementation and link to the library to obtain the generic behavior. An example of a design using this technique is Microsoft Windows, which requires the client code to define the WinMain() function for the Windows application to link.

Another option for the C++ version is to declare the UltimateHook::specific() state handler as follows:

```
QState UltimateHook::specific(UltimateHook *me, QEvent const *e) {
    return me->v_specific(e); /* virtual call */
}
```

Where the member function `UltimateHook::v_specific(QEvent const *e)` is declared as a pure virtual member function in C++. This will force clients to provide implementation for the pure virtual state-handler function `v_specific()` by subclassing the `UltimateHook` class. This approach combines behavioral inheritance with traditional class inheritance. More precisely, Ultimate Hook represents, in this case, a special instance of the Template Method design pattern [GoF 95].

## 5.1.5 Consequences

The Ultimate Hook state pattern is presented here in its most limited version — exactly as it is used in GUI systems (e.g., Microsoft Windows). In particular, neither the generic superstate nor the specific substate exhibits any interesting state machine topology. The only significant feature is hierarchical state nesting, which can be applied recursively within the “specific” substate. For example, at any level, a GUI window can have nested child windows, which handle events before the parent.

Even in this most limited version, however, the Ultimate Hook state pattern is a fundamental technique for reusing behavior. In fact, every state model using the canonical structure implicitly applies this pattern.

The Ultimate Hook state pattern has the following consequences:

- The “specific” substate needs to know only those events it overrides.
- New events can be added easily to the high-level “generic” superstate without affecting the “specific” substate.
- Removing or changing the semantics of events that clients already use is difficult.
- Propagating every event through many levels of nesting (if the “specific” substate has recursively nested substates) can be expensive.

The Ultimate Hook state pattern is closely related to the Template Method OO design pattern and can be generalized by applying inheritance of entire state machines.

## 5.2 Reminder

### 5.2.1 Intent

Make the statechart topology more flexible by inventing an event and posting it to self.

### 5.2.2 Problem

Often in state modeling, loosely related functions of a system are strongly coupled by a common event. Consider, for example, periodic data acquisition, in which a sensor producing the data needs to be polled at a predetermined rate. Assume that a periodic TIMEOUT event is dispatched to the system at the desired rate to provide the stimulus for polling the sensor. Because the system has only one external event (the TIMEOUT event), it seems that this event needs to trigger both the polling of the sensor and the processing of the data. A straightforward but suboptimal solution is to organize the state machine into two distinct orthogonal regions (for polling and processing).2 However, orthogonal regions increase the cost of dispatching events (see the "Orthogonal Component" pattern) and require complex synchronization between the regions because polling and processing are not quite independent.

### 5.2.3 Solution

A simpler and more efficient solution is to invent a stimulus (DATA_READY) and to propagate it to self as a reminder that the data is ready for processing (Figure 5.3). This new stimulus provides a way to decouple polling from processing without using orthogonal regions. Moreover, you can use state nesting to arrange these two functions in a hierarchical relation,3 which gives you even more control over the behavior.

In the most basic arrangement, the "processing" state can be a substate of "polling" and can simply inherit the "polling" behavior so that polling occurs in the background to processing. However, the "processing" state might also choose to override polling. For instance, to prevent flooding the CPU with sensor data, processing might inhibit polling occasionally. The statechart in Figure 5.3 illustrates this option. The "busy" substate of "processing" overrides the TIMEOUT event and thus prevents this event from being handled in the higher-level "polling" superstate.

Further flexibility of this solution entails fine control over the generation of the invented DATA_READY event, which does not have to be posted at every occurrence of the original TIMEOUT event. For example, to improve performance, the "polling" state could buffer the raw sensor data and generate the DATA_READY event only when the buffer

2 This example illustrates an alternative design for the Polling state pattern described in [Douglass 99].
3 Using state hierarchy in this fashion is typically more efficient than using orthogonal regions.

![Figure 5.3: The Reminder state pattern.](img/7492738fd56bd2632c3f3134e0cf0873_246_0.png)

fills up. Figure 5.3 illustrates this option with the if (...) condition, which precedes the postFIFO(me, DATA_READY) action in the “polling” state.

### 5.2.4 Sample Code

The sample code for the Reminder state pattern is found in the directory <qp>\qp c\examples\80x86\dos\tcpp11\reminder. You can execute the application by double-clicking on the file REMINDER.EXE in the dbg\ subdirectory. Figure 5.4 shows the output generated by the REMINDER.EXE application. The application prints every state entry (to “busy” or “idle”) as well as the number of times the TIMEOUT event has been handled in “polling” and “processing,” respectively. Listing 5.2 shows the example implementation of the Reminder pattern from Figure 5.3.

![Figure 5.4: Output generated by REMINDER.EXE.](img/7492738fd56bd2632c3f3134e0cf0873_246_1.png)

The Reminder state pattern posts the reminder event to self. This operation involves event queuing and is not supported by the raw QEP event processor. Therefore the sample code uses the QEP event processor as well as the QF real-time framework, which are both components of the QP event-driven platform. The QF component provides event queuing as well as the time events, both of which are used in the sample code.

```
Listing 5.2 The Reminder sample code (file reminder.c)
(1) #include "qp_port.h" /* QP interface */
    #include "bsp.h" /* board support package */
    enum SensorSignals {
    TIMEOUT_SIG = Q_USER_SIG, /* the periodic timeout signal */
(2) DATA_READY_SIG, /* the invented reminder signal */
    TERMINATE_SIG /* terminate the application */
    }; ........................
    typedef struct SensorTag { /* the Sensor active object */
    QActive super_; /* derive from QActive */
(3) QTimeEvt timeEvt; /* private time event generator */
    uint16_t pollCtr;
    uint16_t procCtr;
(4) } Sensor;
    void Sensor_ctor(Sensor *me); /* hierarchical state machine ... */
    QState Sensor_initial (Sensor *me, QEvent const *e);
    QState Sensor_polling (Sensor *me, QEvent const *e);
    QState Sensor_processing(Sensor *me, QEvent const *e);
    QState Sensor_idle (Sensor *me, QEvent const *e);
    QState Sensor_busy (Sensor *me, QEvent const *e);
    QState Sensor_final (Sensor *me, QEvent const *e);
    /* .................................................... */
    void Sensor_ctor(Sensor *me) {
    QActive_ctor((QActive*)super, (QStateHandler)&Sensor_initial);
(5) QTimeEvt_ctor(&me->timeEvt, TIMEOUT_SIG); /* time event ctor */
    } /* HSM definition--------------------------------------*/
    QState Sensor_initial(Sensor *me, QEvent const *e) {
    me->pollCtr = 0;
    me->procCtr = 0;
(6) return Q_TRAN(&Sensor_polling);
    }
```
