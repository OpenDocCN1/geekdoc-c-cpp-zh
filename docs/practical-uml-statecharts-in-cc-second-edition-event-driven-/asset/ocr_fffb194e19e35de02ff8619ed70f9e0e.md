from the source, while the external transition causes exit and re-entry to the source.
In the bottom row of Figure 2.10, you see the case of the target containing the source.
The local transition does not cause entry to the target, whereas the external transition
causes exit and reentry to the target.

**NOTE**

The HSM-implementation described in Chapter 4 of this book (as well as the HSM imple-
mentation described in the first edition) supports exclusively the *local* state transition
semantics.

# ## 2.3.10 Event Types in the UML

The UML specification defines four kinds of events, each one distinguished by a
specific notation.

+   - *SignalEvent* represents the reception of a particular (asynchronous) signal.
+     Its format is `signal-name '(' comma-separated-parameter-
+     list ')'`.
+   - *TimeEvent* models the expiration of a specific deadline. It is denoted with the
+     keyword `after` followed by an expression specifying the amount of time.
+     The time is measured from the entry to the state in which the TimeEvent is used
+     as a trigger.
+   - *CallEvent* represents the request to synchronously invoke a specific operation.
+     Its format is `operation-name '(' comma-separated-parameter-
+     list ')'`.
+   - *ChangeEvent* models an event that occurs when an explicit Boolean expression
+     becomes TRUE. It is denoted with the keyword `when` followed by a
+     Boolean expression.

A SignalEvent is by far the most common event type (and the only one used in
classical FSMs). Even here, however, the UML specification extends traditional
FSM semantics by allowing the specified signal to be a subclass of another signal,
resulting in polymorphic event triggering. Any transition triggered by a given
signal event is also triggered by any subevent derived directly or indirectly from the
original event.