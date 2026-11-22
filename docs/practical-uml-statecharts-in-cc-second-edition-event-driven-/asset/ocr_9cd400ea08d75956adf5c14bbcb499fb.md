```
DIGIT_0_SIG,
DIGIT_1_9_SIG,
POINT_SIG,
OPER_SIG,
EQUALS_SIG,
OFF_SIG
};
```

> NOTE
> 
> The reserved signals Q_ENTRY_SIG, Q_EXIT_SIG, and Q_INIT_SIG should cause no side effects in state-handler functions that do not have entry actions, exit actions, or initial transitions. The signal 0 (defined internally in the QEP as QEP_EMPTY_SIG_) is reserved as well and should cause a state-handler function to always return the superstate without any side effects.

# 4.5.5 Reserved Events and Helper Macros in QEP

To execute entry/exit actions and initial transitions, the QEP event processor needs to invoke the various state-handler functions and pass to them pointers to event objects containing the reserved signals. For example, to trigger an entry action in the Calc_on() state handler, the event processor calls the Calc_on() function with a pointer to an event that has the signal equal to Q_ENTRY_SIG. To do this efficiently, QEP uses the QEP_reservedEvt_[] constant array of reserved events, defined as follows:

```
QEvent const QEP_reservedEvt_[] = {
    { (QSignal)QEP_EMPTY_SIG_,   (uint8_t)0 },
    { (QSignal)Q_ENTRY_SIG,      (uint8_t)0 },
    { (QSignal)Q_EXIT_SIG,       (uint8_t)0 },
    { (QSignal)Q_INIT_SIG,       (uint8_t)0 }
};
```

> NOTE
> 
> The reserved signal zero, enumerated as QEP_EMPTY_SIG_, is used only internally in QEP and therefore is not defined in the public QEP interface qep.h with the rest of the reserved signals.