The proof is left as an exercise (see Exercise 4.6.5).

Since all the finite projections of $a^0$ are different, by Definition 4.6.5, it cannot have bounded depth. To see this, assume that there is a natural number $n$ such that for all $k \ge n$, $(\text{BSP}^* + \text{PR})(A) \vdash \tau_k(a^0) = a^0$. It then follows from property (4.6.1) that, for all $k \ge n$, $(\text{BSP}^* + \text{PR})(A) + a^0 = a^0$, which in turn implies that for all $k, l \ge n$ with $k \neq l$, $(\text{BSP}^* + \text{PR})(A) \vdash a^0 = a^0$. This contradicts the fact $a^0$ and $a^0$ correspond to different processes in the term model $\mathbb{P}(\text{BSP}^*(A))/\leftrightarrow$. Hence, $a^0$ has unbounded depth.

Note that by Theorem 4.5.4 (Bounded depth) all closed $(\text{BSP} + \text{PR})(A)$-terms are bounded according to Definition 4.6.5. Thus, this example illustrates that the extension of $\text{BSP}(A)$ with prefix iteration is a true extension that allows to describe unbounded-depth processes, as already claimed informally in the introduction to this section.

This section ends with a ground-completeness result.

# **Theorem 4.6.8 (Ground-completeness)** Process theory $\text{BSP}^*(A)$ is a ground-complete axiomatization of the term model $\mathbb{P}(\text{BSP}^*(A))/\leftrightarrow$.

**Proof** The proof is a straightforward adaptation of the proof given in (Fokkink, 1994) for a theory similar to $\text{BSP}^*$ but without empty process. $\square$

As a final remark, it is important to note that prefix iteration can be seen as a simple form of recursion, as process $a^0 p$ can be seen as the solution of the recursive equation $X = a.X + p$. The next chapter is fully devoted to recursion.

# ## Exercises

+   4.6.1 Draw the transition system of the following closed $\text{BSP}^*(A)$-terms:
+   
+   (a) $a^*b^1$,
+   (b) $a^*(b^0c + c.1)$, and
+   (c) $a^*b^*.c^0$
+   
+   (with $a, b, c \in A$).

+   4.6.2 Prove Theorem 4.6.3 (Soundness).

+   4.6.3 Develop the theory $(\text{BSP}^* + \text{PR})(A)$. That is, define $(\text{BSP}^* + \text{PR})(A)$ by extending $\text{BSP}^*(A)$ with the projection operators and axioms of Table 4.5, prove elimination and conservativity results, and give a term model proving soundness and ground-completeness.