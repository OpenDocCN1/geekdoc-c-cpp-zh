![](bbox=[0.09, 0.11, 0.89, 0.59])

Figure 6.9. Reactive system: true FSM showing unsafe states.

This example confirms that model-based analysis reveals one of the design errors we originally discovered by executing the implementation.

# 6.3.2 Liveness

Liveness analysis checks whether something good will happen. It searches for dead states from which goals cannot be reached. We express *liveness requirements* by identifying *accepting states*, where goals have been reached. We define accepting states by writing an *accepting state condition*, a Boolean expression that is supposed to be true in every accepting state. A *dead state* is a state from which an accepting state cannot be reached. For the tools, an accepting state condition is a Boolean field, property, or method labeled with the `[AcceptingStateCondition]` attribute.