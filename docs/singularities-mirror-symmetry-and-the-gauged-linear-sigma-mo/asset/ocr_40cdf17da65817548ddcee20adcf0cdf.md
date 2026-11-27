Consider the morphism $\tilde{\tau}: \text{tot}(A_{U_1}) \to U_1$ forgetting the section of $A_{U_1}$. Define $E := \tilde{\tau}^*(B_{U_1})$. The map $[A_{U_1} \to B_{U_1}]$ defines a section $\beta \in \Gamma(\text{tot}(A_{U_1}), E)$ and the map $\bar{\alpha}$ of (4.3) defines a cosection $\alpha \in \text{hom}(E, \mathcal{O}_{\text{tot}(A_{U_1})})$.

The function $\alpha(\beta)$ is equal to zero by Proposition 3.11. We can therefore define the two-periodic complex $(\alpha, \beta)$ as in Definition 3.10.

# **4.3. The cut-down procedure.**

The space $\text{tot}(A_{U_1})$ lies over $U_1 \subset \text{tot}(A'_1)$, so its relative direction of $\text{tot}(A_{U_1}) \to \mathfrak{Bu}^\circ_{g,n,d}$ is $\text{rank}(A_{U_1}) + \text{rank}(A'_1)$. If we view $E = \tilde{\tau}^*(B_{U_1})$ as an obstruction bundle, the relative virtual dimension over $\mathfrak{Bu}^\circ_{g,n,d}$ is $\text{rank}(A_{U_1}) - \text{rank}(B_{U_1}) + \text{rank}(A'_1) = \chi(\mathbb{R}\pi_*\mathcal{V}) + \text{rank}(A'_1)$ which is too large by $\text{rank}(A'_1)$. This overcounting is due to the fact that we resolved $\mathbb{R}\pi_*\langle V_1 \rangle$ twice. We must correct for this redundancy by choosing an appropriate closed subset of codimension equal to $\text{rank}(A'_1)$.

We have tautological sections $\text{taut} \in \Gamma(\text{tot}(A_{U_1}), \tilde{\tau}^*(A_{U_1}))$ and $\text{taut}' \in \Gamma(U_1, A'_{U_{1,1}})$. Let $f_1: A_{U_1,1} \to A'_{U_{1,1}}$ denote the surjective map from (4.2). Consider the section $\xi := \tilde{\tau}^*(f_1) \circ \text{taut} - \tilde{\tau}^*(\text{taut}') \in \Gamma(\text{tot}(A_{U_1}), \tilde{\tau}^*(A'_{U_{1,1}}))$.

# **DEFINITION 4.2.** Define the substack of $\text{tot}(A_{U_1})$ $\square := \{\xi = 0\}$.

By definition of $\xi$, $\square$ consists of triples $(a_1, a_1, a_2)$ where $a'_1 \in U_1 \subset \text{tot}(A'_1)$, $a_1 \in \text{tot}(A_{U_1,1})|_{a'_1}$, and $a_2 \in \text{tot}(A_{U_1,2})|_{a'_1}$ such that $f_1(a_1) = a'_1$. Because $f_1$ is surjective, $\square$ will be smooth of relative dimension $\text{rank}(A_{U_1})$ over $\mathfrak{Bu}^\circ_{g,n,d}$.

Let $\iota: \square \hookrightarrow \text{tot}(A_{U_1})$ denote the inclusion.

# **DEFINITION 4.3.** Define the Fundamental two-periodic Koszul complex $K_{g,n,d} := \iota^*(\alpha, \beta)$.

The terms of $K_{g,n,d}$ consist of the wedge powers of $\iota^*(E)$.

# **PROPOSITION 4.4.** *The support of* $K_{g,n,d}$ *is contained in* $\overline{\mathcal{M}}_{g,n}(X_w, d)$.

**PROOF.** By [30, Lemma 1.4.1], $\text{supp}(K_{g,n,d}) = Z(\iota^*(\beta)) \cap \{\iota^*(\alpha) \equiv 0\}$.

The locus $Z(\iota^*(\beta))$ is equal to $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d')$ after restricting to $\square$ in $\text{tot}(A_{U_1})$. By Corollary 3.9, the intersection of this with $\{\iota^*(\alpha) \equiv 0\}$ is equal to $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^0 \cap \{d\bar{w} \equiv 0\} = \overline{\mathcal{M}}_{g,n}(X_w, d)$.