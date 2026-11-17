**Definition 6.3.4** Let \(\mathcal{A} = (\Sigma, Q, \mathbb{I}, \mathbb{F}, \mathbb{A}_{\mathbb{R}}, \delta_N)\) be an automaton and \(\Pi_1\) and \(\Pi_2\) be two partitions of \(Q\). We say that \(\mathcal{A}/\Pi_1\) **derives from** \(\mathcal{A}/\Pi_1\), denoted \(\mathcal{A}/\Pi_2 \unknown \mathcal{A}/\Pi_1\), if\(_{def}\) \(\Pi_1\) is finer than \(\Pi_2\).

A partition is finer than another if it has more classes and if being equivalent in the finer partition implies the same in the coarser one. This relation is a partial order on the set of all possible quotient automata of a given automaton and we have the following property:

**Proposition 6.3.1** If an automaton \(\mathcal{A}/\Pi_j\) derives from an automaton \(\mathcal{A}/\Pi_i\) then \(\mathbb{L}(\mathcal{A}/\Pi_i) \subseteq \mathbb{L}(\mathcal{A}/\Pi_j)\).

**Proof** Let \(u = a_1 \cdots a_n\) in \(\mathbb{L}_{\mathbb{F}_{\mathbb{R}}}(\mathcal{A})\). There is a path \(q_{i_0}, a_1, q_{i_1}, \cdots q_{i_{n-1}}, a_n, q_{i_n}\) in \(\mathcal{A}\). By construction \(\widehat{q_{i_0}}a_1 \cdots a_n \widehat{q_{i_n}}\) is a path in \(\overline{\mathcal{A}}\). Furthermore \(\widehat{q_{i_0}} \in \overline{\mathbb{I}}\) and \(\widehat{q_{i_n}} \in \overline{\mathbb{F}}_{\mathbb{A}}\).

**Proposition 6.3.2** The set of all non-deterministic quotient automaton of an NFA \(\mathcal{A}\) together with the partial order \(\le\) is a complete lattice denoted by **LAT**(\(\mathcal{A}\)) for which \(\mathcal{A}\) and the universal automaton are respectively the null element and the universal element.

**Proof** Each partition of the states of \(\mathcal{A}\) defines a point in the lattice. Note also that we can have different points and automata corresponding to an identical language.

# ## 6.3.3 Structural completeness

If the number of automata consistent with a given sample is infinite (as seen in Example 6.3.1, page 124), one might wonder if all these automata make sense. Take for instance the case where the alphabet consists of a, b and c but in the positive examples only letters a and b are seen. Unless there is some external additional knowledge to tell us that extra generalisation to unseen letters (and specifically to c) is a good idea, one can legitimately take the bias that only those letters seen in the learning sample should be mentioned in the learnt solution.

Not only does this bias make sense, but it is necessary in order to achieve identification.

We can be more precise in the case of DFAs by stating that we are only interested in automata that:

+   - use each transition at least once when parsing the learning sample,
+   - are able to parse the learning sample,
+   - have at least one string of the learning sample ending in each final state.

Notice that although the definition is of structural completeness of an automaton with respect to a sample, the definition can be written in a symmetrical way:

**Definition 6.3.5 (Structural completeness for a DFA)** Let \(\mathcal{A}\) be a deterministic finite automaton, \(\mathcal{A} = (\Sigma, Q, q_i, \mathbb{F}_{\mathbb{A}}, \mathbb{F}_{\mathbb{R}}, \delta)\), and \(S_+\) be a finite set of strings over \(\Sigma\). \(\mathcal{A}\) is **structurally complete** with respect to \(S_+\) (and \(S_+\) is **structurally complete** with respect to \(\mathcal{A}\)) if\(_{def}\)