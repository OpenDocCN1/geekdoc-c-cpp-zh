# Algorithm 11.4: $\mathsf{A}_{\mathsf{k}-\mathcal{REV}}$: $k$-reversible automata learning.

```
Input: $k \in \mathbb{N}$, $S$ a sample of a $k$-reversible language $L$
Output: $\mathcal{A}$, a $k$-reversible automaton recognising $S$
\(\mathcal{A} \leftarrow \text{PTA}(S)\);
repeat
  changed \(\leftarrow\) false;
  if \(\exists q, q', p \in Q, q \neq q', \exists a \in \Sigma . (q, q') \subset \delta_N(p, a)\) then
    \(\mathcal{A} \leftarrow \text{MERGE}(\mathcal{A}, q, q')\);
    changed \(\leftarrow\) true
  end
  if not(changed) and \(\exists q, q' \in F : \text{PRED}_k(q) \cap \text{PRED}_k(q') \neq \emptyset\) then
    \(\mathcal{A} \leftarrow \text{MERGE}(\mathcal{A}, q, q')\) ;
    changed \(\leftarrow\) true
  end
  if not(changed) and \(\exists q, q' \in Q, q \neq q', \exists a \in \Sigma : \delta_N(q, a) \cap \delta_N(q', a) \neq \emptyset \wedge \text{PRED}_k(q) \cap \text{PRED}_k(q') \neq \emptyset\) then
    \(\mathcal{A} \leftarrow \text{MERGE}(\mathcal{A}, q, q')\) ;
    changed \(\leftarrow\) true
  end
until not(changed) ;
return \(\mathcal{A}\)
```

![](bbox=[0.1, 0.55, 0.9, 0.68])

Fig. 11.7. Starting the run.

# 11.2.3 A run example of Algorithm $\mathsf{A}_{\mathsf{k}-\mathcal{REV}}$

Let \(S = \{a, aa, abba, abbabba\}\) and \(k = 2\). We start by building the prefix tree acceptor (Figure 11.7).

We can then notice that the pair \((q_{abba}, q_{abbabba})\) is violating: indeed both states are final and have \(ba\) as common predecessor. Therefore the algorithm merges these two states leading to the automaton represented in Figure 11.8.

States \(q_{abb}\) and \(q_{abbabba}\) are violating (Figure 11.8); the algorithm merges them, leading to automaton depicted in Figure 11.9.