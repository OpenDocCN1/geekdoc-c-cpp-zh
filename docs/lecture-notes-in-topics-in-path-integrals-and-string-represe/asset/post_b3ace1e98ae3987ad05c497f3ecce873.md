
Field theories with the “Free kinetic operator” defined through the Minlos’s theorem on a finite volume region \(\Omega \subset R^4\)

\[
\begin{aligned}
\exp \left\{ -\frac{1}{2} \int_{R^4} d^4x \int_{R^4} d^4y \right. \\
\quad \times j(x) \left\{ \chi_\Omega(x) \left[ (-\Delta^2)^{-\alpha} + m_0^2 \right] \chi_\Omega(y) \right\} j(y) \\
= \int_{d_{\alpha, m_0}^{-1}} \mu(\varphi) \exp \left( i \int_{R^4} \varphi(x) j(x) d^4x \right) \}.
\end{aligned}
\] (7.30-a)

Here the integral kernel of the square \(D\)-dimensional Laplacian is given by (for \(\alpha > 1\))

\[
(-\Delta^2)^{-\alpha} = \frac{\Gamma(\frac{D}{2} - \alpha)}{\Gamma(2\alpha) 2^{2\alpha} \pi^{D/2}} (|x-y|^{[4\alpha - D]}).
\] (7.30-b)

Finally, we call attention that in another publication we will address the “differentiability” of the generating functional eq. (7.1) at \(\alpha \to 1\) as defined in the bulk of this section. However it is straightforward to obtain such differentiability for sources \(j(x)\) coupled to field configurations interaction of the form \(\exp(-\delta \varphi^2(x))\varphi(x)\). Note that in this case, the \(N\)-point Taylor’s coefficients of \(Z[j(x)]\) are explicitly given by

\[
\begin{aligned}
\frac{\delta^N Z[j(x)]}{\delta j(x_1) \cdots \delta j(x_N)} |_{j(x)=0} \\
= \int_{C(\Omega)} (d_{\xi^{-1}} \mu)(\varphi) \left( \prod_{\ell=1}^N (\exp(-\delta \varphi^2(x_\ell)) \varphi(x_\ell)) \right) \\
< \infty,
\end{aligned}
\] (7.31)

since the domain of the above functional integral for \(\alpha > 1\) is the space of measurable square integrable functions on \(\Omega\) (and for \(\delta > 0\))

\[
\| e^{-\delta \varphi^2(x)} \varphi(x) \|_{L^2(R)} = (\max_{x \in R} [e^{-\delta \varphi^2 x}]) = C < \infty,
\] (7.32)

leading to the finiteness of eq. (7.31) by the use of the Lebesgue dominated convergence theorem.

The limit of \(\delta \to 0\) on the momentum eq. (7.31) will appear elsewhere.

Finally we wish to point out that non-trivial homological topology of the compact planar two-dimensional domain ([8]) in our path integral can be easily taken into account by the \(\Omega\) set indicator function \(\chi_\Omega(\Omega)\) on eq. (7.30-a) of this section, especially on Fourier space by means of the \(\Omega\)-domain Fourier form factor for \(\Omega\) with holes inside

\[
\hat{I}_k(\Omega) = \left( \int_\Omega d^2\xi \exp(ik\xi) \right);
\] (7.33)

which appears in the expression of the theory's propagator on momentum space for general \(R^D\) space-time

\[
\hat{\mathcal{L}}^{-1}(k, k') = \int_{R^D} \left( \frac{I_Q(k-p)I_Q(p-k')}{p^{2\alpha} + m^2} \right) d^D p \quad (7.34)
\]

and leading thus to the Feynman diagrammatic generating functional on the Fourier space \(Z[\tilde{j}(k)]/Z[0]\)

\[
= \exp \left\{ - \int_\Omega d^D x \left( V \left( \frac{1}{(2\pi)^{D/2}} \int_{R^D} d^D k e^{+ikx} \left( \frac{\delta}{\delta \tilde{j}(k)} \right) \right) \right) \right\} \times \exp \left\{ - \frac{1}{2} \int_{R^D} dk d\tilde{k} \tilde{j}^*(k) \times \left( \int_{R^D} dp \frac{i(k-p)I(k-p')}{p^{2\alpha} + m^2} \right) \tilde{j}(k') \right\} \quad (7.35)
\]

As a last remark, we conjecture that the ultraviolet limit \(\alpha \to 1\) on the usual correlation functions associated to our path integral should be expected to be finite. The argument follows by considering \(||V||_{L^\infty(\Omega)} = 1\), since \(x \to 0\) and thus, obtaining the general structure of the (for instance) two-point function at perturbative order \(N\)

\[
\langle \varphi(x_1)\varphi(x_2) \rangle \sim^{\alpha \to 1} - (\mathcal{L}_{\alpha, m=0}^{-1}(x_1, x_2)) + \sum_{p=1, q=1}^N \left\{ \mathcal{L}_{\alpha, m=0}^{-1}(x_1, x_p) \times [\mathcal{C}_{\alpha}^{-1}(x_i, x_j)]_{pp} \mathcal{L}_{\alpha, m=0}^{-1}(x_q, x_2) \right\} \quad (7.36)
\]

and noting the Laplace formula for evaluating the inverse of the propagator matrix

\[
[\mathcal{L}_{\alpha}^{-1}(x_i, x_j)]_{pp}^{-1} = \frac{1}{\det_{N \times N} \mathcal{L}_{\alpha}^{-1}(x_i, x_j)} \times (C(x_i, x_j))_{pp}, \quad (7.37)
\]

with the cofactor matrix \([C(x_i, x_j)]_{pp}\) associated to the \([\mathcal{L}_{\alpha}^{-1}(x_i, x_j)]\) propagator matrix eq. (7.21). One expects thus that the singular behavior for \(\alpha \to 1\) of the determinant \(\det_{N \times N} \mathcal{L}_{\alpha}^{-1}(x_i, x_j) \sim^{\alpha \to 1} (1-\alpha)^{-N}\), cancels out with the factor \(\sum_{p=1, q=1}^N \mathcal{L}_{\alpha, m=0}^{-1}(x_1, x_p)[C(x_i, x_j)]_{pp} \mathcal{L}_{\alpha, m=0}^{-1}(x_q, x_2) \sim (1-\alpha)^{-N}\), on eq. (7.36).

## 7.4 On the construction of the Wiener Measure

In the next section, we intend to analyze the somewhat different functional-path integral on functional space, mainly due to R.P. Feynman and M. Kac: the so-called geometrodynamical end points fixed field propagator.

However, to define such objects mathematically, one must review the construction of the famous Wiener path measure ([6]-[7]). This is our objective in this short section.

Let us first introduce some notations and mathematical objects.

We first write the time-fixed heat equation Green function on the one-point compactification of the real line \(R\), the interval \([-\frac{\pi}{2}, \frac{\pi}{2}]\) as an integral kernel of a continuous linear functional on the compact support continuous function \(f\) on \(R\). So, let \(\epsilon > 0\) and \(f \in C_c(R)\)

\[
\begin{aligned}
L_\epsilon(f) &= \int_R \frac{\exp[-|x-y|^2/(2\epsilon)]}{(2\epsilon\pi)^{1/2}} f(y)dy \\
&=: G_0(x,y,\epsilon) \\
&= \int_{-\frac{\pi}{2}}^{\frac{\pi}{2}} \left( \frac{\epsilon^{-1}[\tan(\theta_\epsilon)-\tan(\theta)]^2/(2\epsilon)}{(2\pi\epsilon)^{1/2} \cos^2 \theta} \right) f(\tan\theta) d\theta.
\end{aligned}
\] (7.38)

Note that \(\text{supp } f(\tan\theta) \subset (-\frac{\pi}{2}, \frac{\pi}{2})\). For a given \(g(\theta) \in C_c((-\frac{\pi}{2}, \frac{\pi}{2}))\), eq. (7.38) defines a positive continuous linear functional on \(C_0(R)(\bar{f}(\infty) = g(-\frac{\pi}{2}) = g(\frac{\pi}{2}) = 0)\).

Let us define the following projective family of positive linear functionals on \(C_c(\prod_{n=0}^\infty ([-\frac{\pi}{2}, \frac{\pi}{2}]_n))\), firstly defined on the \(\sigma\)-algebra of the infinite variable space \(C_c(\prod_{n=0}^\infty R) \equiv C_0((\bar{R}^\infty))\). For \(N\) a given positive integer fixed, but arbitrary and \(\bar{x}\) a fixed point on \([-\frac{\pi}{2}, \frac{\pi}{2}]\), we consider the projected positive continuous linear functionals (\(\epsilon = \frac{1}{N}\)):

\[
\begin{aligned}
L_x^{(N)}(f(x_1, \dots, x_N)) &= \int_R dx_1 \dots \int_R dx_N (f(x_1, \dots, x_N)) \\
&\quad \times (\hat{G}_0(x, x_1, \epsilon) \dots \hat{G}_0(x_{N-1}, x_N, \epsilon)) dx_1 \dots dx_N.
\end{aligned}
\] (7.39)

We point out the “projective” properties of the family of positive continuous functionals \(\{L_x^{(N)}\}\):

- a) For \(M \le N\),
\[
L_x^{(M)}(f(x_1, \dots x_M)) = L_x^{(N)}(f(x_1, \dots, x_M)) \quad (7.40)
\]
- b) \( C_{c,\text{finite variables}}(\hat{R}^\infty) = \{f \in C_c(\hat{R}^\infty), \text{but with finite variables}\} \) is a dense subset of \( C_c(\hat{R}^\infty) \) (endowed with the usual supremum norm).

All these results above remarked show that there exists the

\[
\lim_{N \to \infty} L_x^{(N)} = L_x^{(\infty)} \text{ on } C_c(\hat{R}^\infty).
\]

Since \(\hat{R}^\infty\) is a compact topological space one can apply the Riesz–Markov theorem to represent \( L_x^\infty \) through a well-defined measure on \(\hat{R}^\infty\) (the Borel \(\sigma\)-algebra of \(\hat{R}^\infty\)).

Note that one could take \(\varepsilon = t/N\) with \(t > 0\), a real fixed, and this obtains the famous Wiener measure ending at \(\bar{x}\) at time \(t\)

\[
L_{x(\cdot,t)}^\infty(f) = \int_{\hat{R}^\infty} d_{x(\cdot,t)}^{\text{Wiener}} \mu[\hat{g}(\sigma)] f[g(\sigma)] \quad (7.41)
\]

where \(g(\sigma) \in \hat{R}^\infty\) is identified with the set of all real functions on \(\hat{R}\) (the "compactified" Wiener path trajectory), with the domain \(\sigma \in [0, t]\).

It is worth remarking that in eq. (7.39), all the "time parameters" are at the same value \(t = \varepsilon\).

It is an open problem to show the existence and uniqueness of the Wiener measure \(d_{x(\cdot,t)}\mu[g(\sigma)]\) under general (different) time steps on eq. (7.39).

It is worth also to note that \(f \in C_c(R^\infty, R)\) by the hypothesis of the Riesz–Markov theorem ([7]).

At this point it is argued that there is a unique "pull-back" of the above constructed Wiener measure on the space of compact paths to the full \(R\) paths. Namely, for \(F \in C_c(C(R, R), R)\) and \(x \in R\)

\[
L_{x(\cdot)}^\infty(F) = \int d_{x(\cdot,t)}^{\text{Wiener}} \mu(X(\sigma)) F(X(\sigma)). \quad (7.42)
\]

The above construction generalizes straightforwardly to \(R^D\) (\(D > 1\)).

We have thus the following theorem (Feynman–Wiener–Kac): Let \((-\Delta)\) be the essential self-adjoint extension of the usual Laplacian acting on \(C_c^\infty(R^D)\).

We have the formula (7.7), for \(F \in C_c(R^D)\) in the sense of the topology of \(C_c(R^D)\)

\[
(e^{-\frac{1}{2}\Delta F})(x) = \int (d_{(x,t)}^{\text{Wiener}} \mu(X(\sigma)) F(X(t)). \quad (7.43)
\]

For general \(F \in L^2(R^D)\), eq. (7.43) is obtained by (unique) extension, since \(((C_c(R^D))^{L^2(R^D)} = L^2(R^D))\).
