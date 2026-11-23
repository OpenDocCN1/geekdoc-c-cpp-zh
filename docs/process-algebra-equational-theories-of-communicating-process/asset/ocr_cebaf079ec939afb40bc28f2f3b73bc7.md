for any closed TCP\(_\tau(A, \gamma)\)-term \(p\) of the form \(p = \sum_{i \in n} a_i.p_i\) with \(a_i \in A_\tau\) and \(p_i\) a closed TCP\(_\tau(A, \gamma)\)-term for some \(n \in \mathbf{N}\).

+   8.6.7 Let x, y, z be TCP\(_\tau(A, \gamma)\)-terms. Prove that Axiom B can be derived from \(x \parallel (\tau.(x+z)+y) = x \parallel (y+z)\) and the other axioms of TCP\(_\tau(A, \gamma)\).

+   8.6.8 Consider the assumption that communication with \(\tau\) is always undefined. Show that without this assumption Axiom SC10 is not valid in the standard term model. Consider theory TCP\(_\tau(A, \gamma)\) without Axiom SC10 and without the assumption that communication with \(\tau\) is impossible. Where does the standard development of this theory go wrong?

+   8.6.9 Prove Theorem 8.6.1 (Elimination).

+   8.6.10 Prove Theorem 8.6.2 (Conservative ground-extension).

+   8.6.11 Prove Theorem 8.6.4 (Expansion theorem).

+   8.6.12 Prove Theorem 8.6.5 (Expansion theorem for free merge).

+   8.6.13 Prove Theorem 8.6.6 (Expansion theorem for handshaking communication).

+   8.6.14 Prove Proposition 8.6.7 (Congruence).

+   8.6.15 Prove Theorem 8.6.9 (Soundness).

+   8.6.16 Prove Theorem 8.6.10 (Ground-completeness).

+   8.6.17 Specialize the set of actions A into a set of names N, a set of conames \(\bar{N}\), and a set of communications C such that for each \(n \in N\), there is exactly one \(\bar{n} \in \bar{N}\) and exactly one \(n.c \in C\). The communication function \(\gamma\) has \(\gamma(n, \bar{n}) = n.c\) and is not defined otherwise. Now define the CCS parallel composition operator \(\parallel^{CCS}\) by the following defining axiom, with x and y arbitrary terms: \(x \parallel^{CCS} y = \tau_C(x \parallel y)\).

Derive the CCS expansion law (see (Milner, 1980; Milner, 1989)) from the theory TCP\(_\tau(A, \gamma)\) extended with this defining axiom, and where A and \(\gamma\) are defined as in this exercise.

# 8.7 Iteration and divergence

In Section 4.6, prefix iteration \(a^*x\) for action \(a\) and term \(x\) has been considered. The introduction of the silent step \(\tau\) implies an additional action-prefix operator \(\tau.-\), so it is natural to also have a look at \(\tau\)-prefix iteration \(\tau^*.-\), sometimes called divergence, capturing the fact that it allows an infinite sequence of \(\tau\) actions to occur. The theory BSP\(_\tau^*(A)\) is the union of theories BSP\(^*(A)\) of Section 4.6 and BSP\(_\tau(A)\), extended with the \(\tau\)-prefix iteration; see Table 8.9.