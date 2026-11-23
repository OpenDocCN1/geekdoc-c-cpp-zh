
$\sigma$ passes through, the menu $menu(t) \subseteq L \cup \{\downarrow\}$, as defined in Definition 12.2.1 (Ready pair, failure pair). A failure trace is a trace $\sigma \in L^*$ of s, together with, for every state $t$ that $\sigma$ passes through, a set $X \subseteq L \cup \{\downarrow\}$ disjoint from the menu, i.e., $X \cap menu(t) = \emptyset$. Thus, the menu, respectively a failure, is given for every state that is traversed in the trace.

The ready-trace set of s is the set of all ready traces of s; the failure-trace set of s is the set of all failure traces of s. Two transition systems s and t are ready-trace equivalent if and only if they have the same ready-trace set, and failure-trace equivalent if and only if they have the same failure-trace set.

Next, consideration is given to notions that are based on the notion of a simulation: a simulation is a one-way bisimulation, and processes are simulation equivalent if and only if there are two simulations, back and forth between the two processes.

### Definition 12.3.3 (Simulation)

Consider a transition-system space with set of states S. A binary relation R on S is a simulation relation if and only if, whenever $(s, t) \in R$ for two states $s, t \in S$, the following transfer conditions hold:

- (i) whenever $s \xrightarrow{a} s'$ for some label a and state $s'$, there is a state $t'$ such that $t \xrightarrow{a} t'$ and $(s', t') \in R$;
- (ii) whenever $s \downarrow$, then $t \downarrow$.

Two transition systems $s, t \in S$ are simulation equivalent if and only if there is a simulation relation R with $(s, t) \in R$ and there is also a simulation relation $R'$ with $(t, s) \in R'$.

The important difference with bisimilarity is that different simulation relations can be used in the two directions. To give an example, the processes $a.(b.1 + 1)$ and $a.(b.1 + 1) + a.1$ are simulation equivalent but not bisimilar.

Finally, consider two extra additions to simulation equivalence.

### Definition 12.3.4 (Completed simulation, ready simulation)

Consider a transition-system space over labels L with set of states S. A binary relation R on S is a completed-simulation relation if and only if it is a simulation relation and, moreover, whenever $(s, t) \in R$ for two states $s, t \in S$, then s is a deadlock state if and only if t is a deadlock state. A binary relation R on S is a ready-simulation relation if and only if it is a simulation relation and, moreover, whenever $(s, t) \in R$ for two states $s, t \in S$, then $menu(s) = menu(t)$.

Two transition systems $s, t \in S$ are completed-simulation equivalent if and only if there is a completed-simulation relation R with $(s, t) \in R$ and there is also a completed-simulation relation $R'$ with $(t, s) \in R'$. Transition systems \(s, t \in S\) are ready-simulation equivalent if and only if there is a ready-simulation relation \(R\) with \((s, t) \in R\) and there is also a ready-simulation relation \(R'\) with \((t, s) \in R'\).

In all, ten semantic notions have been defined. All notions define different semantic equivalence relations on the transition-system space induced by the term algebra of BSP(A). They are related as shown in Figure 12.1.

![](img/619ff34883e27f18a1edbc94b2635249_421_0.png)

Fig. 12.1. Semantic lattice.

Whenever there is a sequence of arrows in Figure 12.1 from one semantic notion to another semantic notion, that means that any pair of transition systems equivalent in the former notion is also equivalent in the latter notion (but not conversely). When such a path of arrows does not exist, the notions are independent; there is a pair of transition systems related under one notion but not the other; and conversely.

The axioms needed for ground-complete axiomatizations of the new semantic notions not axiomatized so far are presented in Table 12.4. The last two axioms are conditional axioms with a condition expressing that the menu of two processes is the same. The first projection \(\pi_1\) from the signature of theory (BSP + PR)(A) is used for this; that is, \(\pi_1(x) = \pi_1(y)\) is used to express that the menu of x (the set of initial steps of x) is equal to the menu of y.

| | |
|---|---|
| \(x, y, z, u, v:\) | |
| \(a.(x + y) = a.(x + y) + a.y\) | S |
| \(a.(b.x + u) + a.(c.y + v) = a.(b.x + c.y + u + v)\) | CT1 |
| \(a.(b.x + u) + a.1 = a.(b.x + u + 1)\) | CT2 |
| \(a.(x + b.y + z) = a.(x + b.y + z) + a.(b.y + z)\) | CS1 |
| \(a.(x + 1) = a.(x + 1) + a.1\) | CS2 |
| \(a.x + a.y = a.x + a.(x + y) + a.y\) | FT |
| \(\pi_1(x) = \pi_1(y) \Rightarrow a.x + a.y = a.(x + y)\) | RT |
| \(\pi_1(x) = \pi_1(y) \Rightarrow a.(x + y) = a.(x + y) + a.y\) | RS |

Table 12.4. Axioms needed for the axiomatization of the equivalences in the semantic lattice (assuming the signature of (BSP + PR)(A), with \(a, b, c \in A\)).

## Theorem 12.3.5 (Soundness, ground-completeness)

- (i) Theory (BSP + S)(A) is a sound and ground-complete axiomatization of the term algebra of BSP(A) modulo simulation equivalence, i.e., for any closed BSP(A)-terms p and q, (BSP + S)(A) \(\vdash p = q\) if and only if p and q are simulation equivalent.

- (ii) Theory (BSP + CT1,2)(A) is a sound and ground-complete axiomatization of the term algebra of BSP(A) modulo completed-trace equivalence, i.e., for any closed BSP(A)-terms p and q, (BSP + CT1,2)(A) \(\vdash p = q\) if and only if p and q have the same completed-trace sets.

- (iii) Theory (BSP + CS1,2)(A) is a sound and ground-complete axiomatization of the term algebra of BSP(A) modulo completed-simulation equivalence, i.e., for any closed BSP(A)-terms p and q, (BSP + CS1,2)(A) \(\vdash p = q\) if and only if p and q are completed-simulation equivalent.

- (iv) Theory (BSP + PR + RT + FT)(A) is a sound and ground-complete axiomatization of the term algebra of (BSP + PR)(A) modulo failure-trace equivalence, i.e., for any closed (BSP + PR)(A)-terms p and q, (BSP + PR + RT + FT)(A) \(\vdash p = q\) if and only if p and q have the same failure-trace sets.

- (v) Theory (BSP + PR + RT)(A) is a sound and ground-complete axiomatization of the term algebra of (BSP + PR)(A) modulo ready-trace equivalence, i.e., for any closed (BSP + PR)(A)-terms p and q, (BSP + PR + RT)(A) \(\vdash p = q\) if and only if p and q have the same ready-trace set.

- (vi) Theory (BSP + PR + RS)(A) is a sound and ground-complete axiomatization of the term algebra of (BSP + PR)(A) modulo ready-simulation equivalence, i.e., for any closed (BSP + PR)(A)-terms p and q, (BSP + PR + RS)(A) \(\vdash p = q\) if and only if p and q are ready-simulation equivalent.

## Exercises

- 12.3.1 Show that the priority operator can be defined in a meaningful way in failure-trace semantics.

- 12.3.2 Show that, if two transition systems are failure-trace equivalent, then they are also failures equivalent, but not conversely. For the counterexample, use the processes in the proof of Proposition 12.3.1 (Priorities in failures and readiness semantics).

- 12.3.3 Show that, if two transition systems are ready-trace equivalent, then they are also failure-trace equivalent, but not conversely. For the counterexample, use the same pair of processes as in the second part of the proof of Theorem 12.2.4 (Semantic relationships).

- 12.3.4 Show that readiness semantics and failure-trace semantics are independent: there is a pair of processes that is ready equivalent but not failure-trace equivalent, and vice versa. Use the examples of the previous two exercises.

- 12.3.5 Show that, if two transition systems are simulation equivalent, then they are also trace equivalent, but not conversely. On the other hand, show that simulation equivalence and completed-trace equivalence are independent, and that simulation equivalence and ready-trace equivalence are independent.

- 12.3.6 Show that, if two transition systems are ready-simulation equivalent, then they are also ready-trace equivalent, but not conversely.

- 12.3.7 Show that completed-simulation equivalence is independent of ready-trace equivalence and independent of failures equivalence.

- 12.3.8 Prove Theorem 12.3.5 (Soundness, ground-completeness).

- 12.3.9 Consider a transition-system space with set of states S. A pair (σ, X) is called a possible future of state s ∈ S if and only if there is a state t ∈ S with s \to t and trace set X. Two transition systems are possible-futures equivalent if and only if their initial states have the same set
