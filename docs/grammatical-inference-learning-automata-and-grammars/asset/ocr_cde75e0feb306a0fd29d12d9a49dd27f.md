+   * One can use counter-examples to find the smallest $k$, i.e. to control generalisation (see Exercise 11.8).
+   * The size of the alphabet is also of great importance: if the size is too small, the resulting automaton (whose number of states is at most $|\Sigma|^k$) may be too small. Having too large an alphabet may result in having to deal with problems of sparseness of data.

# ## 11.2 Look-ahead languages

We introduce another subclass of the regular languages for which positive results can also be obtained: the $k$-reversible languages. The class is composed of regular languages that can be accepted by a DFA such that its reverse is deterministic with a look-ahead of $k$.

# ### 11.2.1 Definition of reversible languages

When reversing the arrows in a DFA we obtain an NFA. This NFA is where the $k$-reversibility property is best understood. We therefore give the definitions in the context of non-deterministic automata. On the other hand, as we are not working with negative data, we do not need to have rejecting states (see page 71), so we will take $\mathbb{F}_{\mathbb{R}} = \emptyset$. Thus we will not represent the rejecting states ($\mathbb{F}_{\mathbb{R}}$).

**Definition 11.2.1 (Reversal automaton)** Let $\mathcal{A} = (\Sigma, Q, \mathbb{I}, \mathbb{F}_{\mathbb{A}}, \delta_N)$ be an NFA. The reversal automaton of $\mathcal{A}$, $\mathcal{A}^r$, is the NFA $(\Sigma, Q, \mathbb{F}_{\mathbb{A}}, \mathbb{I}, \delta_N^r)$ with $\delta_N^r(q, a) = \{q' \in Q : q \in \delta_N(q', a)\}.$

We now define as $k$-successors of a given state the strings of length $k$ that correspond to 'live' paths in the NFA, when parsing from that state.

+   **Definition 11.2.2**
+   * $u$ is a $k$-successor of $q$ if$_{def} |u| = k$ and $\delta(q, u) \neq \emptyset$,
+   * $u$ is a $k$-predecessor of $q$ if$_{def} |u| = k$ and $\delta^r(q, u^r) \neq \emptyset$,
+   * $\text{SUCC}_k(q)$ (respectively $\text{PRED}_k(q)$) is the set of all $k$-successors of $q$ (respectively all $k$-predecessors of $q$).

Note that $\lambda$ is a 0-successor and 0-predecessor of any state.

**Definition 11.2.3** Two states $q$ and $q'$ in an NFA $\mathcal{A} = (\Sigma, Q, \mathbb{I}, \mathbb{F}_{\mathbb{A}}, \delta_N)$ are $k$-ambiguous if$_{def} \text{SUCC}_k(q) \cap \text{SUCC}_k(q') \neq \emptyset$.

Two states are therefore $k$-ambiguous whenever there is a common possible path of length $k$ starting from each. It means that one cannot disambiguate by just looking at the following $k$ symbols. Note that in Figure 11.4, states $q_1$ and $q_3$ are $k$-ambiguous for any value of $k$.