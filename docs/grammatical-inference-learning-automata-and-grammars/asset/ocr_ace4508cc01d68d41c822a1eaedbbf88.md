**Definition 15.3.1 (Pure grammars)** A pure grammar $G = (\Sigma, R, u)$ is a triple where $\Sigma$ is an alphabet, $R \subset \Sigma \times \Sigma^*$ is the set of rules and $u$ is a string from $\Sigma^*$ called the axiom.

Derivation is expressed as in usual context-free grammars. The only difference is that the set of variables and the set of terminal symbols coincide.

**Example 15.3.1** Let $G = (\Sigma, R, b)$ with $\Sigma = \{a, b\}$, $R = \{b \to abb\}$ and the axiom is $b$. The smallest strings in $L(G)$ are $b, abb, aabbb, aababb$. It is easy to see that $L(G)$ is the Lukasziewicz language.

The fact that there is only one alphabet means that in the long term, the different strings involved in a derivation will appear in the sample. This (avoiding the curse of expansiveness) allows learning pure grammars to become feasible, even from text. Some restrictions to the class of grammars nevertheless have to be added in order to obtain stronger results, like those involving polynomial bounds.

**Definition 15.3.2** A pure grammar $G = (\Sigma, R, u)$ is **monogenic** if $u \xRightarrow{*} w \to w'$ means that there are unique strings $v_1$ and $v_2$ such that $w = v_1 x v_2, w' = v_1 y v_2$ and $(xy) \in R$.

A pure grammar $G$ is **deterministic** if $t_{def}$ for each symbol $a$ in $\Sigma$ there is at most one production with $a$ on the left-hand side.

A pure grammar $G$ is **k-uniform** if $t_{def}$ all rules $(l, r)$ in $R$ have $|r| = k$.

A language is pure if there is a pure grammar that generates it. It is deterministic if there is a pure deterministic grammar that generates it. And it is k-uniform if there is a pure k-uniform grammar that generates it.

Let us denote, for an alphabet $\Sigma$, by $\text{PURE}(\Sigma)$, $\text{PURE-DET}(\Sigma)$ and $\text{PURE-k-UNIFORM}(\Sigma)$ the classes respectively of pure, pure deterministic and k-uniform languages over $\Sigma$.

**Example 15.3.2** The Lukasziewicz language, if we consider the pure grammar with the unique rule $b \to abb$, is clearly monogenic and deterministic. It also is 3-uniform, trivially.

**Theorem 15.3.1** The class $\text{PURE}(\Sigma)$ of all pure languages over the alphabet $\Sigma$ is not identifiable in the limit from text.

**Proof.** It is easy to notice that with any non-empty finite language $L$ over $\Sigma$ we can associate a pure grammar of the form $G = (\Sigma \cup \{a\}, R, a)$, with as many rules $(a, w)$ as there are strings $w$ in $L$. Notice that symbol $a$ does not belong to $\Sigma$. In this case we have $L = L(G) \setminus \{a\}$. And since one can also generate infinite languages, the theorem follows easily using Gold’s results (Theorem 7.2.3, page 151).

**Theorem 15.3.2** The class $\text{PURE-k-UNIFORM}(\Sigma)$ of all k-uniform pure languages over the alphabet $\Sigma$ is identifiable in the limit from text.