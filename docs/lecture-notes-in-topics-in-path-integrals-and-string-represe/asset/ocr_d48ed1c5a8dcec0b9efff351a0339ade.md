# 7.3 On the cut-off remotion on a two-dimensional Euclidean QFT model

We start our studies in this section by considering the (bare) euclidean functional integral on a finite volume smooth compact region \(\Omega \subset R^2\) as given below (see ref. [2]) for \(\alpha > 1\), associated to a real scalar field on \(R^2\)

\(\begin{array}{ c }
Z_\alpha(j(x)) = \frac{1}{Z_\alpha(0)} \left\{ \int_{L^2(\Omega)} (d_{\mathcal{L}_\alpha^-}\mu)(\varphi) \right\} \\
\times \exp \left( -g_{bare} \int_{R^2} V(\varphi(x)) d^2x \right) \\
\times \exp \left( i \int_{R^2} j(x)\varphi(x) d^2x \right). \\
\end{array} \quad (7.14)\)

Here the functional measure on the path space of real square integrable function on \(\Omega\), denoted by \(L^2(\Omega)\) is given through the Minlos Theorem (see Section 1) for real field sources \(j(x)\) on \(L^2(R^2)\) and the parameter \(\alpha\) on the range \(\alpha > 1\). Here \(m^2\) is a mass parameter eventually vanishing at the end of our estimate, since we are only interested on the ultraviolet field singularities

\(\begin{array}{ c }
\exp \left\{ -\frac{1}{2} \int_{R^2 \times R^2} d^2x d^2y j(x)(\chi_\Omega(x)((-\Delta)^\alpha + m^2)(x,y)\chi_\Omega(y))j(y) \right\} \\
= \int_{L^2(\Omega)} (d_{\mathcal{L}_\alpha^{++}}\mu)(\varphi) \exp(i\langle j, \varphi \rangle_{L^2(R^2)}). \\
\end{array} \quad (7.15)\)

The interaction potential is a continuous function vanishing at infinite such that it possesses an essential bounded \(L^1(R)\) Fourier Transform (for instance \(V(x) = \frac{1}{\pi} e^{-4x^2} x^4\), etc...). In others words:

\(||V||_{L^\infty(R)} \le ||\hat{V}||_{L^1(R)} < \infty. \quad (7.16)\)

Let us show that by defining the bare coupling constant by the renormalization prescriptions (\(v = \text{vol}(\Omega)\))

\(g_{bare}(\alpha, v) = \frac{g_{rem}}{(1-\alpha)^{1/2}v} \quad (7.17)\)

The functional integral eq. (7.1) has a finite limite at \(\alpha \to 1, v \to \infty\), when understood in the R.P. Feynman sense as an expansive perturbative on the renormalized constant \(g_{rem}\). Namely (see Chapter 5, §5.2, eq. (5.11), [7])

\(Z_{\alpha=1}(j(x)) = \lim_{V \to \infty} \left( \lim_{N \to \infty} \left( \lim_{\alpha \to 1} \left( \lim_{m^2 \to 0} I_N(g_{bare}(\alpha, v), [j]) \right) \right) \right). \quad (7.18)\)