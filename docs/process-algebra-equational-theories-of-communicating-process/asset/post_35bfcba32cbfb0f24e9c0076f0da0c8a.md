
- (i) for all states \(s, t, s' \in S\), whenever \((s, t) \in R\) and \((s, v) \xrightarrow{a} (s', v')\) for some \(a \in A\) and \(v \in BV\) (implying \(v' = effect(a, v)\)), then there is a state \(t'\) such that \((t, v) \xrightarrow{a} (t', v')\) and \((s', t') \in R\);
- (ii) vice versa, for all states \(s, t, t' \in S\), whenever \((s, t) \in R\) and \((t, v) \xrightarrow{a} (t', v')\) for some \(a \in A\) and \(v \in BV\), then there is a state \(s'\) such that \((s, v) \xrightarrow{a} (s', v')\) and \((s', t') \in R\);
- (iii) whenever \((s, t) \in R\) and \((s, v) \downarrow\) for some \(v \in BV\), then \((t, v) \downarrow\);
- (iv) whenever \((s, t) \in R\) and \((t, v) \downarrow\) for some \(v \in BV\), then \((s, v) \downarrow\).

Two transition systems \(s, t \in S\) are bisimilar, denoted by the standard notation as \(s \rightleftharpoons t\), if and only if there is a bisimulation relation \(R\) on \(S\) with \((s, t) \in R\).

At this point, it is possible to define a term model for theory (BSP + GC)(A) along the usual lines. The term algebra consists of the set of (BSP + GC)(A)-terms that are closed with respect to process variables, but not necessarily with respect to propositional variables. The latter is consistent with the fact that the terms define processes whose behavior may depend on the value of propositional variables, of which the value is determined by the initial valuation and the effect of action execution on this valuation. Bisimilarity as defined above is a congruence relation on the resulting algebra of transition systems induced by the term deduction system in Table 10.2. Theory (BSP + GC)(A) is a sound and ground-complete axiomatization of the term model obtained as the quotient algebra of this algebra of transition systems. Note that this model is parameterized with the effect function. The soundness and ground-completeness results hold for any effect function and all terms that are closed with respect to process variables. The theory thus allows to prove the equivalence of processes when they behave the same for all possible effect functions, all possible initial valuations of propositional variables, and all possible values of those variables in any intermediate state. It is not possible to reason about the equivalence of processes for specific effect functions and initial valuations. Section 10.5 introduces a family of operators that makes it possible to reason about processes for specific effect functions and initial valuations.

Theory (BSP + GC)(A) is a conservative ground-extension of the basic theory BSP(A). One way to prove this is along the lines of the proof of the conservativity result given in Section 9.6, Theorem 9.6.2. This proof uses the fact that two closed BSP(A)-terms are bisimilar in the current setting if and only if they are strongly bisimilar as defined in the standard framework of Chapter 3. This last result follows from the observations that, in the underlying transition-system space as introduced in this section, successful termination for a closed BSP(A)-term is independent of the particular valuation of the propositional variables and that all transitions with the same action label originating from a given state in the transition-system space end up in the same state.

## 10.2. Guarded commands

Extension of theory (BSP + GC)(A) to larger theories, including the extension with recursion, does not present problems. Table 10.3 gives theory (TCP + GC)(A, γ), which extends earlier theories (conservatively with respect to closed terms) with axioms concerning the interplay between guarded commands on the one hand, and sequential composition, encapsulation, or parallel-composition operators on the other hand. In combination with Axiom SC1, Axiom GC9, read from right to left, states that communication can only occur if conditions guarding any of the communicating processes are satisfied.

Consideration should be given to the description of communication. If γ(a, b) = c, then effect(c, v) should somehow denote the joint effect of the execution of a and b given some valuation v. If the effects of a and b are contradictory, then they should not be able to communicate, and so c cannot be executed. In line with the earlier observation that theory (BSP + GC)(A) can only be used in to reason about the equivalence of processes that are equivalent for all valuations of propositional variables in all states of the process, it is necessary to require that a communication between actions a and b can only occur if the effects of these two actions are consistent for all valuations. Formally, for any pair of actions a and b, γ(a, b) is defined only if effect(b, effect(a, v)) = effect(a, effect(b, v)) = effect(γ(a, b), v) for all valuations v in BV. Table 10.4 shows the deduction rules of the operational semantics of (TCP + GC)(A, γ) that are related to communication. For further details, see Exercise 10.2.5.

| | |
|---|---|
| (TCP + GC)(A, γ) | |
| (BSP + GC)(A), TCP(A, γ): | |
| x, y: | |
| φ :- (x . y) = (φ :- x) . y | GC7 |
| φ :- (x || y) = (φ :- x) || y | GC8 |
| φ :- (x | y) = (φ :- x) \| y | GC9 |
| φ :- δ_H(x) = δ_H(φ :- x) | GC10 |

Table 10.3. The process theory (TCP + GC)(A, γ) (with φ in FB, H ⊆ A).

### Example 10.2.4 (Guarded commands)

Consider a description of the behavior of a spring. There are actions pull, release and break, and propositional variables extended and malfunction. Action pull takes the variable extended from false to true, and action release takes this value back from true to false.

| | |
|---|---|
| TDS(TCP + GC)(A, γ), effect) | |
| TDS(BSP + GC)(A), effect): | |
| unary: (B^H ⊆ A: binary: ... \| ... \| ... \| ... \| ... : | |
| x, x', y, y': | |
| (x, v) →^a (x', v')   (y, v) →^b (y', v'')   γ(a, b) = c | (x || y, v) →^c (x' || y'', effect(c, v)) |
| (x, v) →^a (x', v')   (y, v) →^b (y', v'')   γ(a, b) = c | (x | y, v) →^c (x' || y'', effect(c, v)) |
| ... | |

Table 10.4. Some operational rules from the term deduction system for (TCP + GC)(A, γ) (with a, b, c ∈ A, v, v', v'' ∈ BV).

Action break can only occur when the spring is extended, and causes a malfunction, changing the value of malfunction from false to true. The spring can only be pulled again, if it has not yet malfunctioned. The spring process can terminate successfully if the spring is not extended or broken. The following recursive specification defines the process Spring with the use of a recursion variable X. There is no communication in this example.

X = 1 + pull.release.(¬malfunction → X)
Spring = X || (1 + extended → break.1).

When assuming the initial valuation that sets propositional variables extended and malfunction to false, process Spring has the expected operational behavior (see Exercise 10.2.4).

## Exercises

- 10.2.1 Derive Axioms A3 and A6 from the other axioms of (BSP + GC)(A).
- 10.2.2 Draw the transition system for term t : (P → a → 1 + P → b → 0). Assume that P, t, and a are as defined in Example 10.2.1 (Transition systems of (BSP + GC)(A)-terms), and assume that b has no effect on the value of propositional variable P. Establish, using Definition 10.2.3 (Bisimilarity), that the transition system is not bisimilar to the transition system of term t.a.1, illustrated in Figure 10.1.
- 10.2.3 Consider the terms t.a.1 || f.1 and t.(P → a.1) || f.1 discussed in Example 10.2.2 (Guarded commands and equivalence of processes), and assume that there is no communication. Draw the transition systems for these two terms, and establish that they are not bisimilar.
- 10.2.4 Draw the transition system of the spring in Example 10.2.4 (Guarded commands) for the concrete initial valuation that sets both variables extended and malfunction to false. Give for each state the variables that are true in that state.
- 10.2.5 Complete the term deduction system given in Table 10.4 for theory (TCP + GC)(A, γ). Prove a soundness and ground-completeness result. Prove that all operators new in (TCP + GC)(A, γ) compared to (BSP + GC)(A) can be eliminated and show that (TCP + GC)(A, γ) is a conservative ground-extension of (BSP + GC)(A).

## 10.3 The inaccessible process

In the course of the explorations performed in the remainder of this chapter, inconsistency of a state can be encountered. This section therefore introduces a new constant ⊥ that denotes an inaccessible state, a state that cannot be entered by the execution of an action. Intuitively, this process denotes a state where false holds. As false can never hold, this is a state that a process can never get into. Sometimes, this process is called (rather contradictorily) the non-existent process. Here, the name inaccessible process is used. The theory BSP⊥(A) extends theory BSP(A) with the extra constant ⊥ and adds two axioms. Table 10.5 gives theory BSP⊥(A), BSP(A) with the inaccessible process. Axiom IP1 explains that in an inaccessible state, it does not matter which extra options are available, as the state will remain inaccessible; Axiom IP2 states that an inaccessible state cannot be entered by executing an action, as the action will be blocked in this case. BSP⊥(A) is a conservative ground-extension of BSP(A); the inaccessible process cannot be eliminated.

| | |
|---|---|
| BSP⊥(A) | |
| BSP(A); | |
| constant: ⊥; | |
| x; | |
| x + ⊥ = ⊥ | IP1 |
| a.⊥ = 0 | IP2 |

Table 10.5. The process theory BSP⊥(A) (with a ∈ A).

The term model for the basic process theory BSP⊥(A) is omitted. Instead,
