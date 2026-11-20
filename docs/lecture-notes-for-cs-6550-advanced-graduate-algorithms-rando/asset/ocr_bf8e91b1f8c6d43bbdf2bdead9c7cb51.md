Now let \(X_0 = \perp, Y_0 = \top\). Then
\[\begin{aligned}
\Pr(T > t) &= \Pr(X_t \neq Y_t) \le E(h(Y_t) - h(X_t)) \\
&= E(h(Y_t)) - E(h(X_t)) \\
\le |V| d_{TV}(P^t(\perp, \cdot), P^t(\top, \cdot)) \\
&= |V| \overline{d}(t).
\end{aligned}\)
as desired.

**Lemma 7.3** \(E(M) = E(T) = 2T_{mix}(1/4) \ln(4|V|)\).

**Proof:** Let \(t = T_{mix}(1/4) \log(4|V|)\). Note, \(T_{mix}(1/4|V|) \le t\). Hence, \(\overline{d}(t) \le 1/2|V|\). Therefore, we have \(\Pr(T > t) \le 1/2\) and hence \(\Pr(T > kt) \le 1/2^k\). Thus
\[
E(T) = \sum_{\ell \ge 0} \Pr(T \ge \ell) \le \sum_{k \ge 0} t \Pr(T \ge kt) \le t \sum_{k \ge 0} \frac{1}{2^k} \le 2t.
\]

# References

[1] James Gary Propp, David Bruce Wilson *Exact Sampling with Coupled Markov Chains and Applications to Statistical Mechanics*, Random Structures Algorithms 9 (1996), no. 1-2, 223–252.