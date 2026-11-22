# ## 4.7.1 Incomplete State Handlers

You should construct only *complete* state handlers, that is, state-handler functions that directly include all state machine elements pertaining to a given state (such as all actions, all transitions, and all guards), so that you or anyone else could at any time unambiguously draw the state in a diagram using only the state-handler function.

The key is the way you break up the code. Instead of thinking in terms of individual C statements, you should think at a higher level of abstraction, in terms of the idioms defined in Sections 4.6.5-4.6.10 for coding states, transitions, entry/exit actions, initial transitions, and guards.

Consider the following problematic implementation of the "on" state handler of the calculator state machine shown before, in Section 4.5.4:

```
```c
QState Calc_on(Calc *me, QEvent const *e) {
    switch (e->sig) {
        ...
        case C_SIG: (
            return Calc_onClear(me);        /* handle the Clear event */
        ...
        }
        return Q_SUPER(&QHsm_top);
    }
    ...
}

QState Calc_onClear(Calc *me) {
    BSP_clear();
    return Q_TRAN(&Calc_on);    /* transition to "on" */
}
```
```

This `Calc_on()` state-handler function differs from the original implementation discussed in Section 4.5.4 only in the way it handles the `C_SIG` signal. Though the problematic implementation is in principle equivalent to the original and would perform exactly the same way, the problematic state handler is *incomplete* because it does not follow the idiom for coding state transition from Section 4.6.9. In particular, the state handler hides the state transition to self triggered by `C_SIG` and from such an incomplete state handler alone you would not be able to correctly draw the state in the diagram.

In summary, perhaps the most important principle to keep in mind while coding state machines with QEP is that the code is as much an implementation as it is a *specification*