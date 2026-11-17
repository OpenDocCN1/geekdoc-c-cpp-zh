```
Algorithm 11.2: $\mathbf{A}_{k-\mathcal{TSS}}$.\nInput: a sample $S$\nOutput: a $k-\mathcal{TSS}$ machine $(\Sigma, I(S), F(S), T(S), C(S))$\n$\Sigma$ is the alphabet used in $S$;\n$I(S) \leftarrow \Sigma^{k-1} \cap \text{PREF}(S)$;\n$C(S) \leftarrow \Sigma^{<k} \cap S$;\n$F(S) \leftarrow \Sigma^{k-1} \cap \text{SUFF}(S)$;\n$T(S) \leftarrow \Sigma^k \cap \{v : uvw \in S\}$;\nreturn $(\Sigma, I(S), F(S), T(S), C(S))$
```

# 11.1.3 The algorithm

Learning $k$-testable languages is really only about finding the prefixes, substrings and suffixes that occur in the data. This can be done through the simple Algorithm $\mathbf{A}_{k-\mathcal{TSS}}$, 11.2.

# 11.1.4 Running the algorithm

Let us run Algorithm 11.2 on an example:

**Example 11.1.2** Let $S = \{a, aa, abba, abbbba\}$ be our learning sample and suppose we choose $k=3$. We will discuss the issue of how we should choose $k$ later. It follows by construction that:

+   * $S = \{a, b\}$
+   * $I(S) = \{aa, ab\}$
+   * $F(S) = \{a, aa\}$
+   * $T(S) = \{abb, bbb, bba\}$
+   * $C(S) = \{a, aa\}$

Building the corresponding automaton using Algorithm 11.1 once the machine is given is straightforward (see Figure 11.2). Hence $\mathbf{A}_{3-\mathcal{TSS}}(S) = a + aa + abbb^*a$.

**Example 11.1.3** In Figure 11.3 we show the corresponding automata for $k=1, k=2$ and $k > 6$.

# 11.1.5 Some properties of the algorithm

**Proposition 11.1.2** $\mathbf{A}_{k-\mathcal{TSS}}(S)$ is the smallest $k-\mathcal{TSS}$ language that contains $S$.

*Proof* If there is a smaller one, some prefix, suffix or substring has to be absent. $\square$