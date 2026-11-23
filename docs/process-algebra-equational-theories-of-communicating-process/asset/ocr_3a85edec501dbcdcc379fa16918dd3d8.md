so-called head-normal-form (HNF) property. This is usually the case. The relations between the recursion principles are visualized in Figure 5.5, where an arrow connecting two principles indicates a logical implication. To formally prove these relations, the HNF property needs to be introduced, and some intermediate results are needed.

![](bbox=[0.15, 0.19, 0.85, 0.37])

Fig. 5.5. Relation between the recursion principles.

**Definition 5.5.24 (Head normal form)** Consider an equational theory $T(A)$ that extends BSP(A), as defined in Definition 2.2.14. The set of *head normal forms* of theory $T(A)$ is inductively defined as follows. The constants 0 and 1 are head normal forms; for any action $a \in A$ and $T(A)$-term $t$, $a.t$ is a head normal form; for any head normal forms $s$ and $t$, $s + t$ is a head normal form. Theorem $T(A)$ is said to satisfy the *head-normal-form (HNF) property* if and only if every guarded $T(A)$-term can be rewritten into a head normal form, i.e., for every guarded $T(A)$-term $s$, there is a head normal form $t$ such that $T(A) \vdash s = t$.

Head normal forms can always be rewritten into a very specific form.

**Proposition 5.5.25 (Head normal forms)** Consider a theory $T(A)$ that extends BSP(A). For any head normal form $t$ of $T(A)$, there is a natural number $n \in \mathbb{N}$ such that, for any $i < n$, there are $a_i \in A$ and $T(A)$-terms $t_i$ such that
$$T(A) \vdash t = \sum_{i < n} a_i.t_i(+1),$$
where the $\sum$ notation is the generalized choice notation introduced in Notation 5.5.19 and the notation ‘(+$)’ for some term $s$ denotes an optional $s$-summand which may or may not be present.

**Proof** Straightforward via induction on the structure of head normal form $t$.