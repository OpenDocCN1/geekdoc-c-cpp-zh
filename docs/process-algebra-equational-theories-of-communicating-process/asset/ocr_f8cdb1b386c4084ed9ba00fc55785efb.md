an operational semantics is given for an equational theory combining the inaccessible process and guarded commands.

Theory (BSP_L + GC)(A), the theory of basic sequential processes with the inaccessible process and guarded commands, simply combines the signature and axioms of theories (BSP + GC)(A) of Table 10.1 and BSP_\perp(A) given above. To give an operational semantics for (BSP_\perp + GC)(A), it is not only necessary to consider valuations of propositional variables, as in the previous section, but it is also necessary to take into account the consistency of states. To do so, a transition-system space as introduced in the previous section is equipped with the following additional set of predicates:

+   • A predicate (., v) \searrow for each v \in BV, denoting the consistency of the operand state for the given valuation.

In the transition-system space that underlies an operational semantics for a process theory with the inaccessible process \perp, predicates (., v) \searrow are needed to distinguish \perp from other processes. In the current context, consistency of states does not depend on the valuation of propositional variables. All these predicates hold for all processes that do not reduce to \perp. Later in this chapter, consistency does depend on the valuations.

Table 10.6 gives the term deduction system underlying the standard term model for theory (BSP_\perp + GC)(A). Compared to the term deduction system given for (BSP+GC)(A) in Table 10.2, Table 10.6 contains extra rules defining the consistency predicates; furthermore, the deduction rules for the termination predicates and the transition relations contain extra consistency requirements in the premises, conforming to the intuition behind the inaccessible process. For example, the rule defining the transition relation for action-prefix operators requires that the process resulting after performing the action should be consistent, in line with Axiom IP2.

Because of the introduction of the consistency predicates, it is necessary to reconsider the notion of bisimilarity.

**Definition 10.3.1 (Bisimilarity)** Assume a transition-system space with states S over the set of labels A. A binary relation R on the set of states S is a bisimulation relation if and only if it satisfies the transfer conditions of Definition 10.2.3 and the following additional conditions:

+   (v) whenever (s, t) \in R and (s, v) \searrow for some v \in BV, then (t, v) \searrow;

+   (vi) whenever (s, t) \in R and (t, v) \searrow for some v \in BV, then (s, v) \searrow.

As before, two transition systems s, t \in S are bisimilar, again denoted s \leftrightarrows t, if and only if there is a bisimulation relation R on S with (s, t) \in R.