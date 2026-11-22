+   (26) A state transition is coded by means of the Q_TRAN() macro (see Listing 3.6(16)).

+   (27) The final return statement is reached only when no case statements have handled the event. The state-handler function returns Q_IGNORED() to the event processor.

> NOTE
> The QFsm_dispatch() function shown in Listing 3.7 cares only whether a state transition has been taken but does not check to see whether the event has been handled or ignored. However, Listing 3.7 does not show the software tracing instrumentation built into the QEP event processor, which indeed makes use of each status value reported by state-handler functions. I discuss the software-tracing instrumentation in Chapter 11.

+   (28) The entry action is coded as a response to the reserved event Q_ENTRY_SIG, which the event processor dispatches to the state-handler function when the state needs to be entered (see Listing 3.6(17)).

+   (29) Entry actions are coded directly.

+   (30) As all other case statements, entry actions are terminated with "return Q_HANDLED()" macro.

> NOTE
> You should never return Q_TRAN() from entry or exit actions!

# 3.6.3 Consequences

The QEP FSM implementation has the following consequences:

+   It is simple and can easily be coded in C.

+   It partitions state-specific behavior and localizes it in separate state-handler functions. These functions have just about the right granularity—neither too fine (as the action functions in the state table or event operations in the State pattern) nor monolithic (as in the nested switch statement technique).