![](bbox=[0.2, 0.05, 0.8, 0.24])

**Definition 11.2.4** An NFA $\mathcal{A} = (\Sigma, Q, \mathbb{I}, \mathbb{F}_A, \delta_N)$ is **deterministic with look-ahead** $k$ $\mathcal{U}_{def}$ given any two different states $q$ and $q'$ in $Q$, such that either $q, q' \in I$ or $q, q' \in \delta_N(p, a)$ (for some $p$ in $Q$), $q$ and $q'$ are not k-ambiguous.

In other words, any two states which may result in a conflicting non-deterministic situation should not be k-ambiguous.

**Example 11.2.1** The automaton represented in Figure 11.4 is not deterministic with look-ahead 1 because b $\in$ SUCC2(q1) and b $\in$ SUCC2(q3) with q1, q3 $\in$ Q. But it is deterministic with look-ahead 2. We can compute the SUCC2 sets: SUCC2(q1) = {aa, bb}, SUCC2(q2) = {aa}, SUCC2(q3) = {ba}, SUCC2(q4) = {aa, ab} and SUCC2(q5) = {aa}. The two ambiguous situations arise between q1 and q3 on one hand and between q2 and q5 on the other.

**Definition 11.2.5** $\mathcal{A}$ is **k-reversible** if_def $\mathcal{A}$ is deterministic and $\mathcal{A}^T$ is deterministic with look-ahead k.

An alternative definition can be given using predecessor sets and thus without using the reversal automaton:

**Definition 11.2.6** $\mathcal{A}$ is k-reversible if_def $\mathcal{A}$ is deterministic and
$$\forall q, q' \in \mathbb{F}_A, q \neq q' \to \text{PRED}_k(q) \cap \text{PRED}_k(q') = \emptyset,$$
$$\delta(q, a) = \delta(q', a), q \neq q' \to \text{PRED}_k(q) \cap \text{PRED}_k(q') = \emptyset.$$

**Example 11.2.2** We show in Figure 11.5 the case of a 3-reversible automaton. Notice that it is not 2-reversible since PRED2(q1) $\cap$ PRED2(q3) = {aa} and both q2 and q5 are final. On the other hand we can compute the PRED3 sets: PRED3(q1) = PRED3(q3) = $\emptyset$, PRED3(q2) = {aaa}, PRED3(q4) = {aab, abb, bab, bbb} and PRED3(q5) = {aaa, baa}. The ambiguous situations arise between q2 and q5 on one hand (because they are both final) and between the pairs (q1, q2) (because $\delta(q1, a) = \delta(q2, a)$) and (q4, q5) (because $\delta(q4, b) = \delta(q5, b)$). Each ambiguous pair is tested and an empty intersection of the predecessor sets is found.

What makes a DFA not be k-reversible is the violation of one of the rules.