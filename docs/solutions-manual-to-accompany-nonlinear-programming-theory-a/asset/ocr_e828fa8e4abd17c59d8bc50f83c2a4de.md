3.61 Let \(\alpha\) be an arbitrary real number, and let \(S = \{x : f(x) \le \alpha\}\). Furthermore, let \(x_1\) and \(x_2\) be any two elements of \(S\). By Theorem 3.5.2, we need to show that \(S\) is a convex set, that is, \(f(\lambda x_1 + (1-\lambda)x_2) \le \alpha\) for any \(\lambda \in [0, 1]\). By the definition of \(f(x)\), we have

\(f(\lambda x_1 + (1-\lambda)x_2) = \frac{g(\lambda x_1 + (1-\lambda)x_2)}{h(\lambda x_1 + (1-\lambda)x_2)} \le \frac{\lambda g(x_1) + (1-\lambda)g(x_2)}{\lambda h(x_1) + (1-\lambda)h(x_2)}.\) (1)

where the inequality follows from the assumed properties of the functions \(g\) and \(h\). Furthermore, since \(f(x_1) \le \alpha\) and \(f(x_2) \le \alpha\), we obtain

\(\lambda g(x_1) \le \lambda \alpha h(x_1)\) and \((1-\lambda)g(x_2) \le (1-\lambda)\alpha h(x_2)\).

By adding these two inequalities, we obtain \(\lambda g(x_1) + (1-\lambda)g(x_2) \le \alpha[\lambda h(x_1) + (1-\lambda)h(x_2)]\). Since \(h\) is assumed to be a positive-valued function, the last inequality yields

\(\frac{\lambda g(x_1) + (1-\lambda)g(x_2)}{\lambda h(x_1) + (1-\lambda)h(x_2)} \le \alpha,\)

or by (1), \(f(\lambda x_1 + (1-\lambda)x_2) \le \alpha\). Thus, \(S\) is a convex set, and therefore, \(f(x)\) is a quasiconvex function. \(\square\)

**Alternative proof:** For any \(\alpha \in R\), let \(S_\alpha = \{x \in S : g(x)/h(x) \le \alpha\}\). We need to show that \(S_\alpha\) is a convex set. If \(\alpha < 0\), then \(S_\alpha = \emptyset\) since \(g(x) \ge 0\) and \(h(x) \ge 0, \forall x \in S\), and so \(S_\alpha\) is convex. If \(\alpha \ge 0\), then \(S_\alpha = \{x \in S : g(x) - \alpha h(x) \le 0\}\) is convex since \(g(x) - \alpha h(x)\) is a convex function, and \(S_\alpha\) is a lower level set of this function. \(\square\)

3.62 We need to prove that if \(g(x)\) is a convex nonpositive-valued function on \(S\) and \(h(x)\) is a convex and positive-valued function on \(S\), then \(f(x) = g(x)/h(x)\) is a quasiconvex function on \(S\). For this purpose we show that for any \(x_1, x_2 \in S\), if \(f(x_1) \ge f(x_2)\), then \(f(x_\lambda) \le f(x_1)\), where \(x_\lambda = \lambda x_1 + (1-\lambda)x_2\), and \(\lambda \in [0, 1]\). Note that by the definition of \(f\) and the assumption that \(h(x) > 0\) for all \(x \in S\), it suffices to show that \(g(x_2)h(x_1) - g(x_1)h(x_2) \le 0\). Towards this end, observe that