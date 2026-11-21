PROOF - Let \(v_h \in V_h\). Then, \(u_h - v_h \in V_h \subset V\), so that

\(a(u - u_h, u_h - v_h) = a(u, u_h - v_h) - a(u_h, u_h - v_h) = \langle f | u_h - v_h \rangle - \langle f | u_h - v_h \rangle = 0 = a(u - u_h, u_h - u) + a(u - u_h, u - v_h).\)

It follows that

\(\kappa \|u - u_h\|_V^2 \le a(u - u_h, u - u_h) = a(u - u_h, u - v_h) \le K \|u - u_h\|_V \|u - v_h\|_V.\)

We conclude that \(C = K/\kappa\) by taking the infimum on \(v_h \in V_h\). This result indeed expresses a consistency property; the error \(u - u_h\) is bounded above by \(C \times\), the distance from \(u\) to the point \(V_h\) that is closest to \(u\). Furthermore, note that the property \(V_h \subset V\) is essential in this context; we say that the approximation space is *conformal*.

When \(a\) is symmetric, we can improve the estimate because in this case

\(a(u - v_h, u - v_h) = a(u - u_h, u - u_h) + a(u_h - v_h, u_h - v_h) + 2 \underbrace{a(u - u_h, u_h - v_h)}_{=0 \text{ since } u_h - v_h \in V_h \subset V} \ge a(u - u_h, u - u_h).\)

This proves that \(a(u - u_h, u - u_h) = \inf \{a(u - v_h, u - v_h), v_h \in V_h\}\), and therefore we are led to the estimate \(\alpha \|u - u_h\|_V^2 \le K \|u - u_h\|_V \|u - v_h\|_V\) for all \(v_h \in V_h\). In fact, in the symmetric case, as mentioned above, \(u_h\) is the orthogonal projection of \(u\) on \(V_h\) for the inner product associated with \(a\).

The convergence of the method is therefore ensured by the following statement.

# THEOREM 2.11. - We assume there exists

+   - a subspace \(\mathcal{V}\), which is dense in \(V\);

+   - a mapping \(r_h : \mathcal{V} \to V_h\), such that for all \(v \in \mathcal{V}\), we have \(\lim_{h \to 0} \|v - r_h(v)\|_V = 0\).

Then, the variational approximation method converges.