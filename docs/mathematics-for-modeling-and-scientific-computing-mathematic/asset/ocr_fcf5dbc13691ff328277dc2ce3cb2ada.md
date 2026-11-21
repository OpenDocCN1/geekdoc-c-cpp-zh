where \(\lim_{h \to 0} \frac{R(u,h)}{\|h\|_{H_0^1}} = 0\). Moreover,

\(\mathscr{J}(u) \ge \int_0^1 \left( \frac{1}{2} \left| \frac{du}{dx}(x) \right|^2 - \sigma u T_{\text{ref}}^4(x) \right) dx \ge \|u\|_{H_0^1}(\|u\|_{H_0^1} - \sigma \|T_{\text{ref}}^4\|_{L^2}), (2.13)\)

implies that \(\lim_{h \to 0} \|h\|_{H_0^1(0,1)} \to 0} \mathscr{J}(u) = +\infty\). We infer from the computation that \(\mathscr{J}\) has a minimum. Indeed, if \((u_n)_{n \in \mathbb{N}}\) designates a minimizing sequence, then \((\mathscr{J}(u_n))_{n \in \mathbb{N}}\) is bounded in \(\mathbb{R}\). It follows that sequence \((u_n)_{n \in \mathbb{N}}\) is bounded in \(L^5([0,1])\) and in the separable Hilbert space \(H_0^1([0,1])\). It therefore has a subsequence that weakly converges in those spaces (see [GOU 11, corollary 7.32]). We can therefore assume that \(u_n \rightharpoonup T\) weakly in \(L^5([0,1])\) and \(\frac{du_n}{dx} \rightharpoonup \frac{dT}{dx}\) weakly in \(L^2([0,1])\). We use the convexity inequalities

\(\int_0^1 \left| \frac{du_h}{dx} \right|^2 dx = \int_0^1 \left| \frac{d(u_n - u)}{dx} \right|^2 dx + 2 \int_0^1 \frac{du}{dx} \frac{d(u_n - u)}{dx} dx + \int_0^1 \left| \frac{du}{dx} \right|^2 dx \ge 2 \int_0^1 \frac{du}{dx} \frac{d(u_n - u)}{dx} dx + \int_0^1 \left| \frac{du}{dx} \right|^2 dx\)

and

\(\int_0^1 |u_n|^q dx \ge \int_0^1 |u|^q dx + q \int_0^1 |u|^{q-2} u (u_n - u) dx\)

where \(|u|^{q-2} u \in L^{q'}(0,1]\) since \((q-1)q' = q\). By making \(n \to \infty\), we thus obtain \(\lim_{n \to \infty} \mathscr{J}(u_n) \ge \mathscr{J}(T)\), so \(T\) is a minimizer of \(\mathscr{J}\). Since \(\mathscr{J}\) is strictly convex, this minimizer is unique. Finally, (2.13) shows that the minimizer \(T\) is characterized by

\(\int_0^1 \left( \frac{dT}{dx} \frac{dh}{dx}(x) + \sigma \left( (T)^3 T - T_{\text{ref}}^4 \right) h(x) \right) dx = 0\)

for all \(h \in H_0^1(0,1]\). In other words, \(T\) is a solution of (2.12).

# 2.1.3. Analysis elements for multidimensional problems

The approach detailed in section 2.1.1 can be adapted to higher dimensions. The analysis involves the preliminary introduction of appropriate functional spaces. We will therefore let \(H^1(\Omega)\) denote the set of square-integrable functions \(u : \Omega \subset \mathbb{R}^p \to\)