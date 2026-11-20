
with \( m^2 \) a positive "mass" parameter.

Let us note that \( \mathcal{L}^{-1} \) is an operator of trace class on \( L^2(R^d) \) if and only if the result below holds true

\( T_{L^2(R^d)}(\mathcal{L}^{-1}) = \int d^d k \frac{1}{k^{2\alpha} + m^2} = \tilde{C}(\nu) m^{(\frac{d}{2} - 2)} \times \left\{ \frac{\pi}{2\alpha} \csc \frac{\nu \pi}{2\alpha} \right\} < \infty \) (8.11)

namely if

\( \alpha > \frac{d}{2} \) (8.12)

In this case, let us consider the double functional integral with functional domain \( L^2(R^d) \)

\( Z[j, k] = \int d_G^{(0)}[\beta[v(x)]] \times \int d_{\mathcal{L}_0}^{(0)} \mu[\varphi] \times \exp \left\{ i \int d^d x (j(x) \varphi(x) + k(x) v(x)) \right\} \) (8.13)

where the Gaussian functional integral on the fields \( V(x) \) has a Gaussian generating functional defined by a \( \hat{f}_1 \)-integral operator with a positive-definite kernel \( g(|x - y|) \), namely

\( Z^{(0)}[k] = \int d_G^{(0)}[\beta[v(x)]] \exp \left\{ i \int d^d x k(x) v(x) \right\} = \exp \left\{ - \frac{1}{2} \int_{\Omega} d^d x \int_{\Omega} d^d y (k(x) g(|x - y|) k(y)) \right\} \) (8.14)

By a simple direct application of the Fubini-Tonelli theorem on the exchange of the integration order on eq. (8.13), leads us to the effective \( \lambda \varphi^4 \) - like well-defined functional integral representation

\( Z_{eff}[j] = \int d_{\mathcal{L}_0}^{(0)} \mu[\varphi] [\varphi(x)] \exp \left\{ - \frac{1}{2} \int_{\Omega} d^d x d^d y |\varphi(x)|^2 g(|x - y|) |\varphi(y)|^2 \right\} \times \exp \left\{ i \int_{\Omega} d^d x j(x) \varphi(x) \right\} \) (8.15)

Note that if one introduces from the beginning a bare mass parameter \( m_{bare}^2 \) depending on the parameters \( \alpha \), but such that it always satisfies eq. (8.11) one should obtain again eq. (8.15) as a well-defined measure on \( L^2(R^d) \). Of course that the usual pure Laplacian limit of \(\alpha \to 1\) on eq. (8.10), will need a renormalization of this mass parameter (\(\lim_{\alpha \to 1} m_{bare}^\alpha(\alpha) = +\infty\)) as much as it has been done in previous studies.

Let us continue our examples by showing again the usefulness of the precise determination of the functional - distributional structure of the domain of the functional integrals in order to construct rigorously these path integrals without complicated lattice limit processes ([2]).

Let us consider a general \(R^d\) Gaussian measure defined by the Generating functional on \(S(R^d)\) defined by the \(\alpha\)-power of the Laplacian operator \(-\Delta\) acting on \(S(R^d)\) with a small infrared regularization mass parameter \(\mu^2\) as considered in eq. (8.1-a)

```
\(Z_{(0)}[j] = \exp \left\{ -\frac{1}{2} \langle j, ((-\Delta)^\alpha + \mu_0^2)^{-1} j \rangle_{L^2(R^d)} \right\}\)
\(= \int_{E^{d \times N}(S(R^d))} d_\alpha^0[\mu] \varphi[j] \exp(i\varphi(j))\)
(8.16)
```

An explicit expression in momentum space for the Green function of the \(\alpha\)-power of \((-\Delta)^\alpha + \mu_0^2\) given by

```
\(((-\Delta)^\alpha + \mu_0^2)^{-1}(x - y) = \int \frac{d^d k}{(2\pi)^d} e^{ik(x-y)} \left( \frac{1}{k^{2\alpha} + \mu_0^2} \right)\)
(8.17)
```

Here \(\bar{C}(\nu)\) is a \(\nu\)-dependent (finite for \(\nu\)-values!) normalization factor. Let us suppose that there is a range of \(\alpha\)-power values that can be chosen in such way that one satisfies the constraint below

```
\(\int_{E^{d \times N}(S(R^d))} d_\alpha^0[\mu](\varphi)[\|\varphi\|_{L^2(R^d)}]^{2j} < \infty\)
(8.18)
```

with \(j = 1, 2, \cdots, N\) and for a given fixed integer \(N\), the highest power of our polynomial field interaction. Or equivalently, after realizing the \(\varphi\)-Gaussian functional integration, with a space-time cutoff volume \(\Omega\) on the interaction to be analyzed on eq. (8.16)

```
\(\left| \int_\Omega d^d x [(-\Delta)^\alpha + \mu_0^2]^{-1}(x, x) \right| \le |vol(\Omega)| \times \left( \int \frac{d^d k}{k^{2\alpha} + \mu_0^2} \right)^j\)
\(= \left| \left[ C_\nu(\mu_0)^{\left(\frac{d}{2} - \alpha\right)} \times \left( \frac{\pi}{2\alpha} \cos \frac{\nu \pi}{2\alpha} \right) \right]^j \right| < \infty\)
(8.19)
```

For \(\alpha > \frac{d}{2}\), one can see by the Minlos theorem that the measure support of the Gaussian measure eq. (8.16) will be given by the intersection Banach space of measurable Lebesgue functions on \( R'^n \) instead of the previous one \( E^{alg}(S(R'^n)) \) ([4]-[6]).

\(\mathcal{L}_{2N}(R'^n) = \bigcap_{j=1}^N (L^2(R'^n))\) (8.20)

In this case, one obtains that the finite - volume \( P(\varphi)_2 \) interactions

\(\exp \left\{ - \sum_{j=1}^N \lambda_{2j} \int_{\Omega} (\varphi^2(x))^j dx \right\} \le 1\) (8.21)

is mathematically well-defined as the usual pointwise product of measurable functions and for positive coupling constant values \( \lambda_{2j} \ge 0 \). As a consequence, we have a measurable functional on \( L^1(\mathcal{L}_{2N}(R'^n); d_\alpha^{(0)} \mu[\varphi]) \) (since it is bounded by the function 1). Thus, it makes sense to consider mathematically the well-defined path - integral on the full space \( R'^n \) with those values of the power \( \alpha \) satisfying the constraint eq. (8.17).

\( Z[j] = \int_{\mathcal{L}_{2N}(R'^n)} d_\alpha^{(0)} \mu[\varphi] \exp \left\{ - \sum_{j=1}^N \lambda_{2j} \int_{\Omega} \varphi^{2j}(x) dx \right\} \times \exp(i \int_{R'^n} j(x)\varphi(x)) \) (8.22)

Finally, let us consider an interacting field theory in a compact spacetime \( \Omega \subset R'^n \) defined by an integer even power \( 2n \) of the Laplacian operator with Dirichlet Boundary conditions as the free Gaussian kinetic action, namely

\( Z^{(0)}[j] = \exp \left\{ -\frac{1}{2} \langle j, (-\Delta)^{-2n} j \rangle_{L^2(\Omega)} \right\} \\
= \int_{W_2^n(\Omega)} d_{(2)}^{(0)} \mu[\varphi] \exp(i \langle j, \varphi \rangle_{L^2(\Omega)}) \) (8.23)

here \( \varphi \in W_2^n(\Omega) \) - the Sobolev space of order \( n \) which is the functional domain of the cylindrical Fourier Transform measure on the Generating functional \( Z^{(0)}[j] \), a continuous bilinear positive form on \( W_2^{-n}(\Omega) \) (the topological dual of \( W_2^n(\Omega) \)) ([4]-[6]).

By a straightforward application of the well-known Sobolev immersion theorem, we have that for the case of

\( n - k > \frac{n}{2} \) (8.24)

including \( k \) a real number the functional Sobolev space \( W_2^k(\Omega) \) is contained in the continuously fractional differentiable space of functions \( C^k(\Omega) \). As a consequence, the domain of the Bosonic functional integral can be further reduced to \(C^k(\Omega)\) in the situation of eq. (8.24)

\(\displaystyle Z^{[0]}[j] = \int_{C^k(\Omega)} d_{(2n)}^{(0)}\mu[\varphi] \exp\{i(j,\varphi)_{L^2(\Omega)}\}\) (8.25)

That is our new result concerning the Wiener theorem on Brownian paths in the case of \(n=1, k=\frac{1}{2}\) and \(v=1\)

Since the bosonic functional domain on eq. (8.25) is formed by real functions and not distributions, we can see straightforwardly that any interaction of the form

\(\displaystyle \exp \left\{ -g \int_\Omega F(\varphi(x)) d^n x \right\}\) (8.26)

with the non-linearity \(F(x)\) denoting a lower bounded real function (\(\gamma > 0\))

\(\displaystyle F(x) \ge -\gamma\) (8.27)

is well-defined and is integrable function on the functional space \((C^k(\Omega), d_{(2n)}^{(0)} \mu[\varphi])\) by a direct application of the Lebesgue theorem

\(\displaystyle \left| \exp \left\{ -g \int_\Omega F(\varphi(x)) d^n x \right\} \right| \le \exp\{+\gamma\}\) (8.28)

At this point we make a subtle mathematical remark that the infinite volume limit of eq. (8.25)-eq. (8.26) is very difficult, since one loses the Garding - Poincaré inequality at this limit for those elliptic operators and, thus, the very important Sobolev theorem. The probable correct procedure to consider the thermodynamic limit in our Bosonic path integrals is to consider solely a volume cutoff on the interaction term Bosonic Gaussian action as in eq. (8.22) and there search for vol(\(\Omega\)) -> \(\infty\) ([7]-[10]).

As a last remark related to eq. (8.23) one can see that a kind of "fishnet" exponential generating functional

\(\displaystyle Z^{[0]}[j] = \exp \left\{ -\frac{1}{2} \langle j, \exp\{-\alpha \Delta\} j \rangle_{L^2(\Omega)} \right\}\) (8.29)

has a Fourier transformed functional representation defined on the space of the infinitely differentiable functions \(C^\infty(\Omega)\), which physically means that all field configurations making the domain of such path integral has a strong behavior like purely nice smooth classical field configurations.

As a last important point of this note, we present an important result on the geometrical characterization of massive free field on an Euclidean Space-Time ([10]).
