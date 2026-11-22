of the highlighted initial transition in “stateA1” that targets “stateA21.” The problem is that “stateA21” is not a substate of “stateA1” and therefore the state machine in Figure 4.8(B) is ill-formed according to the UML semantics. Coding such an initial transition in QEP will crash the event processor.

# 4.7.7 Code Outside the switch Statement

As the QEP user, you need to understand that each event that dispatched the state machine through the function `QHsm_dispatch()` might potentially cause invocation of many state-handler functions and some of them might be called more than once. This is because the event processor needs to call state-handler functions to perform hierarchical event processing, to handle entry/exit actions and initial transitions, or simply to discover the nesting level of a given state. Therefore, you should not assume that a state-handler function would be called exactly once for a given event, so you should avoid any code outside the main `switch` statement dedicated to events, especially if the code has side effects.

For example, the following state-handler function is certainly inefficient, and probably incorrect, because the `for` loop executes every time the state handler is invoked, which is not just for the events enlisted as cases in the switch statement.

```
QState MyHSM_stateA(MyHSM *me, QEvent const *e) {
    for (i = 0; i < N; ++i) { /* PROBLEMATIC: expensive loop outside switch */
        doSomethingExpensive();
    }
    switch (e->sig) {
        ...
    }
    return Q_SUPER(&QHsm_top);
}
```

You should even avoid allocating and initializing any automatic variables outside the main `switch` statement. I specifically recommend using braces after each `case` statement so that you can allocate and initialize automatic variables locally in each individual `case` statement. The following code snippet illustrates the situation: