Then, we can conclude from the inclusion12

\(\mathscr{Y}^\perp \subset H_{0,k}^{1,\kappa}.\)
[2.46]

Indeed, it implies13 \((H_{0,k}^{1,\kappa})^\perp \subset (\mathscr{Y}^\perp)^\perp = \overline{\mathscr{Y}}\), with \(\overline{\mathscr{Y}} = \mathscr{Y}\), by (2.45). Now, if for all \(p \in L^2([0, L]), (u, v) \in H_0^1\) satisfies

\(\int_0^L p(x) \left( -\frac{dv}{dx}(x) + kv(x) \right) \, \mathrm{d}x = 0\)

(which is equivalent to \((u, v) \in \mathscr{Y}^\perp\)), then we have \(-\frac{dv}{dx}(x) + kv(x) = 0\) a. e. \(x \in ]0, L[\) (so, \((u, v) \in H_{0,k}^{1,\kappa}\)). To finish the proof, it remains to show (2.45), which is a product of the following statement.

# LEMMA 2.13.— For \(k \neq 0\), the (linear and continuous) operator

\(A : p \in L^2([0, L]) \longmapsto \left( \frac{dp}{dx} \right) \left( \frac{1}{kp} \right) \in H^{-1}([0, L])\)

has a closed range.

PROOF.— Consider a sequence \((p_n)_{n \in \mathbb{N}^*}\) such that \((Ap_n)_{n \in \mathbb{N}}\) converges in \(H^{-1}(]0, L[)\): there exists \(p, q \in H^{-1}(]0, L[)\), such that \(\lim_{n \to \infty} p_n = p\) and \(\lim_{n \to \infty} \frac{dp_n}{dx} = q\) in \(H^{-1}(]0, L[)\). This implies that for all \(\varphi \in C_c^\infty(]0, L[)\), we have

\(\int_0^L p_n \varphi \, \mathrm{d}x \xrightarrow[n \to \infty]{} p(\varphi)\)

as well as

\(\frac{dp_n}{dx}(\varphi) = -\int_0^L p_n(x) \frac{d\varphi}{dx}(x) \, \mathrm{d}x \xrightarrow[n \to \infty]{} q(\varphi) = -p\left( \frac{d\varphi}{dx} \right)\)

which indeed means that \(q = \frac{dp}{dx}\). In fact, we can show that the operator \(\frac{d}{dx}\), which is linear and continuous for \(L^2(]0, L[)\) in \(H^{-1}(]0, L[)\), has a closed range and extend this property to all dimensions. This property is a consequence of a general statement, which is detailed in Appendix 3.

12 Here, for a subspace \(Z \subset H^{-1} \times H^{-1}\), we denote as \(Z^\perp\) the set of \((u, v) \in H_0^1\), such that for all \((\lambda, \mu) \in Z\), we have \(\lambda(u) + \mu(v) = 0\); for more information on these orthogonality notions, the reader may refer to [BRÉ 05, section II.5].

13 See [BRÉ 05, proposition II.12]