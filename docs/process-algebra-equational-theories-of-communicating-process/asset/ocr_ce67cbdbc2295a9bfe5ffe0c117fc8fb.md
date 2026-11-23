+   12.1.4 Prove that completed-trace equivalence is a congruence relation on closed BSP(A)-terms. Investigate a sound and ground-complete axiomatization.

+   12.1.5 Extend the interpretation tr of closed BSP(A)-terms of Definition 12.1.3 into trace sets to sequential composition. Consider the extra axiom x · (y + z) = x · y + x · z. Show that the extension of theory TSP(A) of Table 6.1 with this extra axiom and Trace Axiom TR leads to a sound and ground-complete axiomatization of the model of trace sets T(A).

+   12.1.6 Extend the interpretation of closed BSP(A)-terms of Definition 12.1.3 into trace sets to parallel composition. Develop a sound and ground-complete axiomatization of T(A) based on process theory BCP(A, γ) of Table 7.1. Note that, for trace sets, equality (x + y)||z = x||z + y||z holds. Can you develop an alternative sound and ground-complete axiomatization that does not use the auxiliary left-merge and communication-merge operators?

+   12.1.7 Show that trace theory, BSPρ(A), is a sound and ground-complete axiomatization of the term algebra P(BSP(A)) modulo trace equivalence, i.e., for any closed BSP(A)-terms p and q, BSPρ(A) ⊢ p = q if and only if their trace sets are equal.

+   12.1.8 Consider the silent action τ in trace semantics. Should it be possible to distinguish τ.1 from 1?

# 12.2 Failures and readiness semantics

It turned out that deadlock behavior is not preserved in standard trace semantics. It is preserved by completed-trace equivalence that adds deadlock information to traces. This section defines another semantics, failures semantics, that also adds extra information about deadlock behavior to the trace set of a process, and that therefore also preserves deadlock behavior. In the course of defining failures semantics, also a variant is considered, called readiness semantics. Both readiness semantics and failures semantics are used in concurrency theory. Again, the point of departure is a transition-system space, but also a more direct representation is considered.

**Definition 12.2.1 (Ready pair, failure pair)** Let s be a state in the set of states S of a transition-system space over the set of labels L. Let σ ∈ L* be a trace from s to a state t ∈ S. Let menu(t) ⊆ L ∪ {{}} be the menu of t, i.e., its set of outgoing transitions, including ↓ if t has a termination option. The pair (σ, menu(t)) is called a ready pair of s, and for each X ⊆ (L ∪ {{}}) \ menu(t),