![](bbox=[0.14, 0.08, 0.86, 0.23])

![](bbox=[0.14, 0.26, 0.86, 0.41])

![](bbox=[0.14, 0.44, 0.86, 0.57])

Now states $q_{ab}$ and $q_{abbab}$ are the violating pair and the algorithm merges them, leading to a new automaton (Figure 11.10).

The algorithm halts and returns the automaton from Figure 11.10 which is 2-reversible.

It can be noticed that if $k=1$, further merges are necessary, such as for instance $q_a$ and $q_{aa}$.

# 11.2.4 Properties

We study here the convergence of the algorithm. First we give some more properties concerning the $k$-reversible languages:

**Proposition 11.2.2** A (regular) language $L$ is $k$-reversible if and only if $\forall u_1, u_2, v \in \Sigma^*$, $(u_1v)^{-1}L \cap (u_2v)^{-1}L \neq \emptyset$ and $|v| = k \implies (u_1v)^{-1}L = (u_2v)^{-1}L$.

**Proof** The proposition states that if two strings are prefixes of a string of length at least $k$, then the strings are Nerode-equivalent. This corresponds to a rewriting of Definition 11.2.6. $\square$