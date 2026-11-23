BSP_T(A) |-
(v) = \sum_{v \xrightarrow{a} t} a.(s) + \sum_{v' \xrightarrow{}, v' \neq s} a.(v') + [v \downarrow]
= \sum_{v \xrightarrow{a} t} a.(t) + \sum_{v' \xrightarrow{}, v' \neq s} a.(v') + [v \downarrow]
= \sum_{R(v) \xrightarrow{} R(t)} a.(R(t)) + ...
= \sum_{R(v) \xrightarrow{} R(t)} a.(R(v')) + [R(v) \downarrow]
= { R(v) | R(v') , v' \neq t }

+   • The distance between v and s is more than one. By induction, for all states w such that v \to w for some a, BSP_T(A) |- (w) = (R(w)). Then,
+   BSP_T(A) |- (v) = \sum_{v \xrightarrow{a} w} a.(w) + [v \downarrow]
+   = \sum_{v \xrightarrow{a} w} a.(R(w)) + [v \downarrow]
+   = \sum_{R(v) \xrightarrow{} R(w)} a.(R(w)) + [R(v) \downarrow]
+   = R(v) \xrightarrow{} R(w)
+   = { R(v) }

This last result implies that also BSP_T(A) |- (g) = <R(g)> = (h), completing the proof.

So far in this book, closed terms have been used both to refer to syntactical objects in an equational theory and to the transition systems obtained from them in an operational semantics. In the remainder of this section, it is desirable to distinguish these two meanings of a closed term. Therefore, let [[p]] denote the transition system obtained from closed BSP_T(A)-term p via the term deduction system of BSP_T(A) defined earlier in this section.

# Lemma 8.4.13 For closed BSP_T(A)-term p, BSP_T(A) |- ([[p]]) = p.

Proof Via induction on the structure of term p; see Exercise 8.4.4.

Finally, it is possible to establish the desired ground-completeness result.

# Proof (of Theorem 8.4.5 (Ground-completeness)).

Let p and q be closed BSP_T(A)-terms. Assume that P(BSP_T(A)) /_tb |= p = q. Then, by definition, [[p]] ~=_rb [[q]]. Let g and h be the unique normal forms with respect to the rewriting system of Definition 8.4.9 (Rewriting system) of the transition systems [[p]] and [[q]], respectively: