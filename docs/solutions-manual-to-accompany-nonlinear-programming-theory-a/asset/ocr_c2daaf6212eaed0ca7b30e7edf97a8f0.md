exercise such that $\nabla g_i(\bar{x})'d \le 0$ for \(i \in J\), and $\nabla g_i(\bar{x})'d < 0$ for \(i \in I - J \neq \emptyset\), we have by taking the inner product of (2) with \(d\) that

$$
\sum_{i \in J} u_i \nabla g_i(\bar{x})'d + \sum_{i \in I - J} u_i \nabla g_i(\bar{x})'d = 0,
$$

which yields a contradiction since the first term above is nonpositive and the second term above is strictly negative because \(u_i > 0\) for at least one \(i \in I - J \neq \emptyset\). Thus \(u_0 > 0\), and so \(\bar{x}\) is a KKT point. $\square$

**5.20** Let \(g(d) \equiv d'd - 1 \le 0\) be the nonlinear defining constraint. Then \(\nabla g(\bar{d})'\bar{d} = 2\bar{d}'\bar{d}\). Hence \(G_1\) is the set \(G'\) defined in the text, and so by Lemma 5.2.1, we have that \(T \subseteq G_1\). Therefore, we need to show that \(G_1 \subseteq T\). Let \(d\) be a nonzero vector from \(G_1\). If \(\bar{d}'d < 0\), i.e., \(\nabla g(\bar{d})'d < 0\), then we readily have that \(d \in D\) (see the proof of Lemma 4.2.4 for details), and hence, \(d \in T\). Thus, suppose that \(\bar{d}'d = 0\). Then \(d\) is tangential to the sphere \(d'd \le 1\). Hence, since \(C_2 < 0\), and \(C_1 d \le 0\) with \(d \neq \bar{d}\), there exists a sequence \(\{d_k\}\) of feasible points \(d_k \to \bar{d}\), \(d_k \neq \bar{d}\), and \(d_k'd_k = 1\) such that \(\frac{d}{\|d\|} = \lim_{k \to \infty} \frac{d_k - \bar{d}}{\|d_k - \bar{d}\|}\). Therefore, \(d \in T\).