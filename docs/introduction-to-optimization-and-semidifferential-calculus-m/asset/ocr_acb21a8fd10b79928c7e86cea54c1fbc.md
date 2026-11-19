(see, for instance, J.-P. AUBIN and H. FRANKOWSKA [1, Dfn. 1.1.1 and the footnotes, p.17] and R. T. ROCKAFELLAR and R. J.-B. WETS [1]). Condition (H3) (i) is equivalent to the following condition:

\(\forall \{t_n\} \text{ such that } t_n \searrow 0, \quad X(0) \cap \limsup_{t_n \searrow 0} X(t_n) \neq \varnothing. \quad (5.7)\)

Indeed, if condition (H3) (i) is verified, then for the \(x_0 \in X(0)\) and the subsequence

\(0 \le d_{X(t_{n_k})}(x_0) \le \|x_0 - x_{n_k}\| \to 0 \implies \liminf_{k \to \infty} d_{X(t_{n_k})}(x_0) = 0\)
\(\implies x_0 \in \limsup_{k \to \infty} X(t_{n_k}).\)

Conversely, if \(x_0 \in X(0) \cap \limsup_{t_n \searrow 0} X(t_n)\),

\(\exists \{t_{n_k}\} \text{ such that } \lim_{k \to \infty} d_{X(t_{n_k})}(x_0) = \liminf_{t_n \searrow 0} d_{X(t_n)}(x_0) = 0.\)

Therefore, for each \(k\), there exists \(k' \ge k\) such that

\(d_{X(t_{n_{k'}})}(x_0) < 1/k \text{ and } \exists x_{n_{k'}} \text{ such that } \|x_0 - x_{n_{k'}}\| - d_{X(t_{n_{k'}})}(x_0) < 1/k,\)

\(\|x_0 - x_{n_{k'}}\| < 2/k, \text{ and } x_{n_{k'}} \to x_0 \text{ as } k \to \infty.\)

# **Remark 5.2.**

This theorem, and in particular the last part of property (5.5), extends a former result by B. LEMAIRE [1, Thm. 2.1, p. 38] in 1970, where sequential compactness of the set X was assumed. It also completes and extends Theorem 1 in the thesis of J.-P. ZOLÉSIO [1] in 1979 and the specific application to the semidifferentiality of the least eigenvalue presented at the NATO Advanced Institute by J.-P. ZOLÉSIO [2] in 1980. For a similar theorem in the framework of the generalized gradient the reader is referred to F. H. CLARKE [2, sec. 2.8, pp. 85–95] in 1983.

**Proof of Theorem 5.1.** 54 (i) We first establish upper and lower bounds to the differential quotient

\(\frac{\Delta g(t)}{t}, \quad \Delta g(t) \stackrel{\text{def}}{=} g(t) - g(0).\)

Choose arbitrary \(x_0\) in \(X(0)\) and \(x_t\) in \(X(t)\). Then, by definition,

\(G(t, x_t) = g(t) \le G(t, x_0),\)
\(-G(0, x_t) \le -g(0) = -G(0, x_0).\)

Add up the above two inequalities to obtain

\(G(t, x_t) - G(0, x_t) \le \Delta g(t) \le G(t, x_0) - G(0, x_0).\)