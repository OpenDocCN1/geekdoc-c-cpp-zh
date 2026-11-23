Give a transition system for the process Counter. Show that this counter specification is derivably equivalent to the counter specification of Exercises 5.6.3 and 5.6.4.

+   6.6.6 Consider the recursive specification {X = a.(Y . a1), Y = a.(Y . Z) + a.1, Z = a.1 + 1}. Draw the transition system of X (and observe that it is a transition system with unbounded branching).

+   6.6.7 Find two non-bisimilar transition systems that are both solutions of the (unguarded) recursive equation X = X . a1 + b.1.

+   6.6.8 Consider again recursive specification {X = X . a1 + a1 } of the last subsection. Give a different solution for this recursive specification than the one already given. Give a plausible argument why any solution of this recursive specification must be infinitely branching.

+   6.6.9 Prove or disprove that TSP_rec(A) is a conservative ground-extension of BSP_rec(A). (Please inform the authors of any solution to this exercise.)

# 6.7 Renaming, encapsulation, and skip operators

In Exercises 5.6.3, 5.6.4 and 6.6.5, a counter was also considered that can also be specified as a stack over a trivial singleton data type. However, for the stack, different action names are used (push, pop) than for the counter (plus, minus). In the exercises, the names were just changed without any further consideration. Often, it is desirable to have such a renaming inside the theory, in order to be able to deal with this in a more formal and precise way. This is not difficult to do. This section briefly presents the extension of the basic theory BSP(A) with renaming and two related families of operators, namely encapsulation and skip operators. The extension of TSP(A) with renaming is left as Exercise 6.7.7.

Suppose f is a renaming function, i.e., f is a function on atomic actions, f : A -> A. Then, a renaming operator \rho_f can be defined on process terms. Table 6.6 shows the extension of BSP(A) with renaming operators.

It is straightforward to obtain an elimination theorem and a conservativity theorem. Also the operational rules are not difficult; see Table 6.7. Again, it is a useful exercise to show that the resulting term model admits a soundness and a ground-completeness theorem.

The remainder of this section covers two other operators that turn out to be very useful: an operator that can block a certain action, and an operator that can skip a certain action. The former can be considered a renaming into 0, the latter a renaming into 1. Suppose H is a set of atomic actions, i.e., H \subseteq A. The operator \partial_H blocks execution of actions from H, and leaves other actions