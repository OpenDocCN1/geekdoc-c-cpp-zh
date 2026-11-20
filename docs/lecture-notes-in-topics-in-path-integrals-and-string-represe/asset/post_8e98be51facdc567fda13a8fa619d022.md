
## 7.3 On the cut-off removal on a two-dimensional Euclidean QFT model

We start our studies in this section by considering the (bare) euclidean functional integral on a finite volume smooth compact region \(\Omega \subset R^2\) as given below (see ref. [2]) for \(\alpha > 1\), associated to a real scalar field on \(R^2\)

\[
\begin{array}{ c }
Z_\alpha(j(x)) = \frac{1}{Z_\alpha(0)} \left\{ \int_{L^2(\Omega)} (d_{\mathcal{L}_\alpha^-}\mu)(\varphi) \right\} \\
\times \exp \left( -g_{bare} \int_{R^2} V(\varphi(x)) d^2x \right) \\
\times \exp \left( i \int_{R^2} j(x)\varphi(x) d^2x \right). \\
\end{array} \quad (7.14)
\]

Here the functional measure on the path space of real square integrable function on \(\Omega\), denoted by \(L^2(\Omega)\) is given through the Minlos Theorem (see Section 1) for real field sources \(j(x)\) on \(L^2(R^2)\) and the parameter \(\alpha\) on the range \(\alpha > 1\). Here \(m^2\) is a mass parameter eventually vanishing at the end of our estimate, since we are only interested on the ultraviolet field singularities

\[
\begin{array}{ c }
\exp \left\{ -\frac{1}{2} \int_{R^2 \times R^2} d^2x d^2y j(x)(\chi_\Omega(x)((-\Delta)^\alpha + m^2)(x,y)\chi_\Omega(y))j(y) \right\} \\
= \int_{L^2(\Omega)} (d_{\mathcal{L}_\alpha^{++}}\mu)(\varphi) \exp(i\langle j, \varphi \rangle_{L^2(R^2)}). \\
\end{array} \quad (7.15)
\]

The interaction potential is a continuous function vanishing at infinite such that it possesses an essential bounded \(L^1(R)\) Fourier Transform (for instance \(V(x) = \frac{1}{\pi} e^{-4x^2} x^4\), etc...). In other words:

\(||V||_{L^\infty(R)} \le ||\hat{V}||_{L^1(R)} < \infty. \quad (7.16)\)

Let us show that by defining the bare coupling constant by the renormalization prescriptions (\(v = \text{vol}(\Omega)\))

\(g_{bare}(\alpha, v) = \frac{g_{ren}}{(1-\alpha)^{1/2}v} \quad (7.17)\)

The functional integral eq. (7.1) has a finite limit at \(\alpha \to 1, v \to \infty\), when understood in the R.P. Feynman sense as an expansive perturbative on the renormalized constant \(g_{ren}\). Namely (see Chapter 5, §5.2, eq. (5.11), [7])

\(Z_{\alpha=1}(j(x)) = \lim_{V \to \infty} \left( \lim_{N \to \infty} \left( \lim_{\alpha \to 1} \left( \lim_{m^2 \to 0} I_N(g_{bare}(\alpha, v), [j]) \right) \right) \right). \quad (7.18)\)

### Theorem 1. The functional $I_{N,\alpha}(g_{bare}(\alpha, v), [j])$ satisfies the upper bound at the limit $\alpha \to 1$

\[
\lim_{N \to \infty} \left( \lim_{\alpha \to 1} |I_{N,\alpha}(g_{bare}(\alpha, v), [j]|) \right) \le C^2 \exp(C)
\]

where the constant $C$ is given by

\[
C = (4\pi)^{1/2} g_{ren} \|\tilde{V}\|_{L^\infty(R)}.
\]

**Proof:** By noting that $\int_{C(\Omega)} (d_{\mathcal{L}_\alpha^{-1}} \mu)(\varphi) \exp(ik\varphi(x)) = 0$, one has the following result eq. (7.8) (see [2]), where the integral kernel of the our "free" propagator is given explicitly by (for $\alpha > 1$; see Appendix A)

\[
\mathcal{L}_{\alpha, m^2=0}^{-1}(x_i, x_j) = \chi_\Omega(x) \left[ \left( \frac{1}{(2\pi)}(|x_i - x_j|^{\alpha(1-1)}) \left( \frac{\Gamma(1-\alpha)}{\Gamma(\alpha)} 2^{2(1-\alpha)} \right) \right] \right] \chi_\Omega(y).
\]

\[
I_{N,\alpha}(g_{bare}(\alpha, v), [j]) = \sum_{n=0}^N \left\{ \frac{(-1)^n}{n!} (g_{bare}(\alpha, v))^n \int^\Omega d^2x_1 \dots d^2x_n \right.
\]
\[
\left. \times \int_R \frac{dk_1}{(2\pi)^{1/2}} \dots \int_R \frac{dk_n}{(2\pi)^{1/2}} (\tilde{V}(k_1) \dots \tilde{V}(k_n)) \right.
\]
\[
\left. \times \left[ \int_{C(\Omega)} (d_{\mathcal{L}_\alpha^{-1}} \mu)(\varphi) \exp \left( \sum_{l=1}^n ik_l \varphi(x_l) \right) \right. \right.
\]
\[
\left. \left. \times \exp \left( i \int_\Omega j(x) \varphi(x) d^2x \right) \right] \right\}
\]

As a consequence of the positiveness of the "kinetic" Green function $\mathcal{L}_\alpha^{-1}(x, y)$; one has

\[
I_{N,\alpha}(g_{bare}(\alpha, v), [j]) \le 1 + \left\{ \sum_{n=1}^N \frac{(\|g_{bare}(\alpha, v)\|)^n}{n!} (\|\tilde{V}\|_{L^\infty(\Omega)})^n \int_\Omega d^2x_1 \dots d^2x_n \right.
\]
\[
\left. \times \left[ -\frac{\text{det}}{[N \times N]} [\mathcal{L}_{\alpha, m^2}^{-1}(x_i, x_j)] \right] \right\}.
\]

Note that due to the continuity on the infrared cut-off mass parameter, it is possible to consider directly its limit on the determinant formed by the Green's functions.

At this point we note the Taylor expansion of the below written object

\[
L_N(\alpha, v) = \int_\Omega d^2x_1 \cdots d^2x_N \prod_{1 \le i \le N, 1 \le j \le N}^{-1/2} [\mathcal{L}_\alpha^{-1}(x_i, x_j)]
= (1-\alpha)^{N/2} C_N + (1-\alpha)^{\frac{1}{2} + m_1 N} C_{N+1} + \dots \quad (7.22)
\]

with

\[
C_N = v^N(4\pi)^{N/2} \left( \det \begin{array}{c} [A_{i,j}] \\ 1 \le i \le N \\ 1 \le j \le N \end{array} \right)^{-1/2} \quad (7.23\text{-a})
\]

and the matrix \([A_{i,j}]\) is defined by the rule

\[
[A_{ij} = \begin{cases} 0 & \text{if } i=j \\ 1 & \text{if } i \neq j \end{cases} \quad (7.23\text{-b})
\]

It yields thus ([2], [3]) for \(N > 1\)

\[
\lim_{V \to \infty} \left( \lim_{\alpha \to 1} |(g_{bare}(\alpha, v) L_N(\alpha, v))| \right)
= \lim_{V \to \infty} \left\{ \lim_{\alpha \to 1} \left[ \left| \left( \frac{g_{ren}}{(1-\alpha)v} \right)^N L_N(\alpha, v) \right| \right] \right\}
= \lim_{V \to \infty} \left( \lim_{\alpha \to 1} \left\{ \frac{(g_{ren})^N}{v^N [(1-\alpha)^{N/2}]} \right. \right.
\]
\[
\left. \left. \times \left[ (1-\alpha)^{N/2} V^N (4\pi)^{N/2} ((-1)(N-1)(-1)^N)^{-1/2} ] \right\} \right)
= (g_{ren})^N \frac{1}{(N-1)!^{1/2}} (4\pi)^{1/2} N \quad (7.24)
\]

We have thus the uniform bound on the "interaction order" \(N\) in our Euclidean QFT model

\[
\lim_{V \to \infty} \lim_{\alpha \to 1} (\langle I_{N, \alpha}(g_{bare}(\alpha, v), [j]) \rangle)
\le 1 + \left\{ \sum_{N=2}^M \frac{(4\pi)^{N/2}}{N!} \frac{(g_{ren})^N}{(N-1)!^{1/2}} \right.
\]
\[
\left. \times \|\bar{V}\|_{L^\infty(\Omega)}^N \right\}
\le C^2 \left( \sum_{N=0}^\infty \frac{C^N}{N!} \right)
= C^2 \exp(C) \quad (7.25)
\]

with

$C = |g_{ren}| \cdot ||\tilde{V}||_{L^\infty(R)}^{1/2}.$ (7.26)

Note that we have used the elementary estimate to arrive at eq. (7.25) for $N > 1$

$\frac{1}{(N-1)^{1/2}} \le 1, \quad \text{for } N \ge 2.$ (7.27)

We conclude that the functional path integral eq. (7.14) under the renormalization coupling constant eq. (7.17) and rigorous Feynman perturbative definition eq. (7.18) has a finite limit for $\alpha = 1$.

It is worth noting that one could also consider the most general multiplicative renormalization including the functional form of the interaction

$g_{bare}(\alpha, v||\tilde{V}||_{L^\infty(\Omega)}) = \frac{g_{ren}}{(1-\alpha)^{1/2}||\tilde{V}||_{L^\infty(\Omega)}}.$ (7.28)

Now allowing interactions satisfying the constraint $\tilde{V}(k) = \lim_{\ell \to \infty} \tilde{V}_\ell(k)$ with $||\tilde{V}(k)||_{L^\infty(\Omega)} = \ell \in \mathbb{N}^+$.

It is worth to recall that we have proven that the full generating functional eq. (7.14) at $\alpha \to 1$ as defined by a Feynman's perturbative series: Feynman's diagrams renormalized order by order in a power series expansion on the bare coupling constant is finite and it is a continuous functional on the source space $j(x) \in L^2(\Omega)$.

However it appears that the use of the propagator prescription

$\tilde{L}_{\alpha, m^2=0}^{-1}(x_i, x_j) = \chi_\Omega(x) \left( \left[ \frac{1}{4\pi} \frac{\Gamma(1-\alpha)}{\Gamma(\alpha)} 2^{2(1-\alpha)} \right. \right.$
$\times |x-y|^{2(\alpha-1)} - \frac{4\pi}{(1-\alpha)} \right) \chi_\Omega(y),$ (7.29)

which converges on the $D'(R^2)$ L. Schwartz distributional sense to the usual non positive definite two-dimensional Laplacian Green function for $\alpha \to 1$ does not lead to well defined Euclidean QFT generating functional. A result already expected since Massless 2D Euclidean QFT Theories built already as perturbation around free scalar Massless fields on $R^2$ does not make mathematical sense due to the fact that the two-dimensional Laplacian Green function does not belongs to the “Fourier Transformable” Tempered Distributional Space $S'(R^2)$, a fact already observed a long time ago by S. Coleman ([4]) and fully used by G. 't Hooft on his studies on $(QCD)_2$ – solubility at large number colors ([5]).

Another point worth calling attention in this Section is that the same proof works out for a class of four-dimensional analytically regularized Euclidean
