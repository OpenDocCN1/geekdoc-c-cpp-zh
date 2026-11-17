# ## 9.2 Learning from membership queries alone

In the previous section we used algorithm LSTAR to prove that DFAs were learnable when we could access an Oracle that answered membership and strong equivalence queries. A reasonable question is to try to learn with less powerful queries. We prove here that membership queries alone are insufficient to learn DFAs. In fact, we prove the stronger result that we can also use subset queries and weak equivalence queries, without doing much better.

The intuition is to keep in mind **lock automata**: these automata recognise just one string of length $n$. With a two-letter alphabet there are $2^n$ such automata, each of size $n$. It is easy to see that to discard the $2^n - 1$ other automata, one will need $2^n - 1$ queries...

# **Lemma 9.2.1** _If class_ $\mathcal{L}$ _contains a non-empty set_ $L_\cap$ _and n sets_ $L_1, \dots, L_n$ _such that_ $\forall i, j \in [n] L_i \cap L_j = L_\cap$_, any algorithm using membership, weak equivalence and subset queries needs in the worst case to make n-1 queries._

Proof. The Oracle will answer each query as follows:
• To MQ($\epsilon$) with $x \in L_\cap$, Yes, and the learner cannot discard any language.
• To MQ($x$) with $x \in L_1 \setminus L_\cap$, NO, and only language $L_1$ can be discarded by the learner.
• To WEQ($L_\cap$), NO, and only language $L_\cap$ can be discarded by the learner.
• To WEQ($L_i$), NO, and only language $L_i$ can be discarded.
• To SSQ($L_\cap$), YES, and no language can be discarded.
• To SSQ($L_i$), NO, with counter-example $x_i$ from $L_i \setminus L_\cap$ and only language $L_i$ can be discarded.

# **Corollary 9.2.2** $\mathcal{DFA}(\Sigma)$ _cannot be identified by a polynomial number of membership, weak equivalence and subset queries._

Proof. Let us consider $L_\cap = \emptyset$, and $L_i = \{m_i\}$ where $m_j$ is the number $i$ written in base 2 over $n$ bits using alphabet $\{0, 1\}$. Therefore, as this class is of size $2^n + 1$ and corresponds exactly to the situation covered by Lemma 9.2.1, a total of $2^n$ membership queries, subset queries and weak equivalence queries will be needed to learn.

# ## 9.3 Learning from equivalence queries alone

The goal of this section is to give the **approximate fingerprints** proof (see Section 7.5.4) that equivalence queries alone are insufficient for tractable learning of DFAs. The result, as a corollary, applies to more complex classes. The proof is due to Dana Angluin, and is as instructive as the result itself.

# **Theorem 9.3.1** $\mathcal{DFA}(\Sigma)$ _cannot be identified by a polynomial number of strong equivalence queries._

The rest of the section is devoted to the proof of Theorem 9.3.1. Let us first describe the idea.