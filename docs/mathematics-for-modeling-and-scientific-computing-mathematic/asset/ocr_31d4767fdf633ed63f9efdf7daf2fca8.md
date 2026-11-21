the functional space that we identified for the analysis of the problem. Let \(\{e_n, n \in \mathbb{N}\}\) be a family of functions on \([0, 1]\), such that

\(\begin{aligned} e_n \in H^1(]0, 1[), \quad e_n(0) = e_n(1), \\ \int_0^1 e_n(x)e_m(x) \, dx + \int_0^1 \frac{d}{dx}e_n(x) \frac{d}{dx}e_m(x) \, dx = \delta_{nm}, \end{aligned}\)

and for all \(f \in H_0^1(]0, 1[\)), we have

\(\begin{aligned} \lim_{N \to \infty} \left\| f(x) - \sum_{n=0}^N \eta_n e_n(x) \right\|_{H_0^1} = 0, \\ \eta_n = \int_0^1 \left( f(x)e_n(x) + \frac{d}{dx}f(x)\frac{d}{dx}e_n(x) \right) \, dx. \end{aligned}\)

![](bbox=[0.156, 0.41, 0.816, 0.745])

**Figure 2.14.** Example 2: FV, FD numerical and exact solutions; error curve for \(L^\infty\) norm for FD (x) and FV (o) methods on a regular grid (log-log scale, line with slope 2). For the color version of this figure, see www.lste.co.uk/goudon/mathmodel.zip