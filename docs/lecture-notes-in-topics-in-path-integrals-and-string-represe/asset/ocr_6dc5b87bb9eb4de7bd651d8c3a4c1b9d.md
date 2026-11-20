\(\alpha \to 1\) on eq. (8.10), will needed a renormalization of this mass parameters (\(\lim_{\alpha \to 1} m_{bare}^\alpha(\alpha) = +\infty\)) as much as it has been done in previous studies.

Let us continue our examples by showing again the usefulness of the precise determination of the functional - distributional structure of the domain of the functional integrals in order to construct rigorously these path integrals without complicated lattice limit processes ([2]).

Let us consider a general \(R^d\) Gaussian measure defined by the Generating functional on \(S(R^d)\) defined by the \(\alpha\)-power of the Laplacean operator \(-\Delta\) acting on \(S(R^d)\) with a small infrared regularization mass parameter \(\mu^2\) as considered in eq. (8.1-a)

```
\(Z_{(0)}[j] = \exp \left\{ -\frac{1}{2} \langle j, ((-\Delta)^\alpha + \mu_0^2)^{-1} j \rangle_{L^2(R^d)} \right\}\)
\(= \int_{E^{d \times N}(S(R^d))} d_\alpha^0[\mu] \varphi[j] \exp(i\varphi(j))\)
(8.16)
```

An explicit expression in momentum space for the Green function of the \(\alpha\)-power of \((-\Delta)^\alpha + \mu_0^2\) given by

```
\(((-\Delta)^\alpha + \mu_0^2)^{-1}(x - y) = \int \frac{d^k k}{(2\pi)^\nu} e^{ik(x-y)} \left( \frac{1}{k^{2\alpha} + \mu_0^2} \right)\)
(8.17)
```

Here \(\bar{C}(\nu)\) is a \(\nu\)-dependent (finite for \(\nu\)-values!) normalization factor. Let us suppose that there is a range of \(\alpha\)-power values that can be choosen in such way that one satisfies the constraint below

```
\(\int_{E^{d \times N}(S(R^d))} d_\alpha^0[\mu](\varphi)[\|\varphi\|_{L^2(R^d)}]^{2j} < \infty\)
(8.18)
```

with \(j = 1, 2, \cdots, N\) and for a given fixed integer \(N\), the highest power of our polynomial field interaction. Or equivalently, after realizing the \(\varphi\)-Gaussian functional integration, with a space-time cutt off volume \(\Omega\) on the interaction to be analyzed on eq. (8.16)

```
\(\left| \int_\Omega d^d x [(-\Delta)^\alpha + \mu_0^2]^{-1}(x, x) \right| \le |vol(\Omega)| \times \left( \int \frac{d^k k}{k^{2\alpha} + \mu_0^2} \right)^j\)
\(= \left| \left[ C_\nu(\mu_0)^{\left(\frac{d}{2} - \alpha\right)} \times \left( \frac{\pi}{2\alpha} \cos \frac{\nu \pi}{2\alpha} \right) \right]^j \right| < \infty\)
(8.19)
```

For \(\alpha > \frac{d}{2}\), one can see by the Minlos theorem that the measure support of the Gaussian measure eq. (8.16) will be given by the intersection Banach