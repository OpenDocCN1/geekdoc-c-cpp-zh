# 4.4 Hierarchical State-Handler Functions

In QEP, states are represented as state-handler functions that handle all events in the state they implement. The hierarchical state-handler functions use exactly the same signature QStateHandler as nonhierarchical state handler functions, as described in Section 3.6 of Chapter 3. The only extension to the nonhierarchical implementation technique discussed before is that a hierarchical state handler must additionally inform the event processor about the nesting level of the state. When the hierarchical state handler does *not* handle the event, the handler must provide the superstate so that the event processor can invoke the superstate handler function, per the semantics of state nesting (see Section 2.3.2). The hierarchical state-handler function provides this additional information to the event processor very similarly as it informs the event processor about a state transition. A state handler sets the state variable to the superstate handler and returns a special status information that distinguishes this situation from a state transition.

# 4.4.1 Designating the Superstate (Q_SUPER() Macro)

When a hierarchical state handler function does not handle the current event, it returns the macro Q_SUPER() to the event processor, which is defined as follows:

```
#define Q_RET_SUPER ((QState)3)
#define Q_SUPER(super_) \
((QHsm *me)->state = (QStateHandler)(super_), Q_RET_SUPER)
```

The Q_SUPER() macro is defined using the *comma expression*. A comma expression is evaluated from left to right, whereas the type and value of the whole expression is the rightmost operand. The rightmost operand is in this case the status of the operation (superstate), which is returned from the state-handler function. The pivotal aspect of this design is that the Q_SUPER() macro can be used with respect to structures derived (inheriting) from QHsm, which in C requires explicit casting (upcasting) to the QHsm base structure (see the sidebar “Single Inheritance in C” in Chapter 1).

# 4.4.2 Hierarchical State-Handler Function Example in C

Listing 4.4 shows an example of a hierarchical state-handler function that corresponds to the state “int1” in the calculator statechart in Figure 2.18. State “int1” controls entering the integer part of the first operand.