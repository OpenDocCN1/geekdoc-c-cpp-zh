
case of the previous section eq. (4.23)

```
A(\rho_1^\mu, \dots, \rho_N^\mu) = \frac{1}{Z} \left\{ \int D^\xi F[X_\mu(\xi)] \right.
\times \exp \left[ -\frac{1}{\pi \alpha'} \int_{R^2} \frac{1}{2} (\partial X_\mu \partial X_\mu)(\xi) d^2\xi \right]
\times \exp \left[ -\gamma^2 \int_{R^2} (\partial^2 X_\mu)(\partial^2 X_\mu)(\xi) d^2\xi \right]
\times \left[ \int_{R^{2N}} d^2\xi_j \left( \prod_{j=1}^N \exp(ip_{\mu j} X_\mu(\xi_j)) \right) \right] \right\}.
```

Since eq. (4.30) is a Gaussian Functional Integral, One obtains an exact result, where we have used the result

```
\left[ \frac{1}{(\pi \alpha')} (-\partial^2) + \gamma (\partial^2)^2 \right]^{-1} (\xi, \xi_1)
:= \pi \alpha' \left[ \left( -\frac{1}{2\pi} \ln |\xi - \xi'| \right) - \frac{1}{2\pi} \left( K_0 \left( \left( \frac{1}{\pi \alpha' \gamma^2} \right)^{1/2} |z - z'| \right) \right) \right].
```

Namely:

```
A(\rho_1^\mu, \dots, \rho_N^\mu)
= \int_{R^{2N}} d^2\xi_1 \dots d^2\xi_N
\times \left( \prod_{j=1}^N (\xi_i - \xi_j) - \frac{i p_i \cdot p_j}{\pi \alpha'} \right)
\times \left( \exp \left[ -\frac{\alpha'}{2} \sum_{i<j}^N K_0 \left( \left( \frac{1}{\pi \alpha' \gamma^2} \right)^{1/2} |\xi_i - \xi_j| \right) \right] \right).
```

Unfortunately, it appears that the corrections coming from the string extrinsic functions do not modify the usual Veneziano-Virasoro bosonic closed string spectrum. But a clear proof of this no-go result is still missing.

At this point we analyze the vacuum string energy for the domain \(\Omega_{R,T}\) being a rectangle of sizes \(0 \le \xi_1 \le R\), \(0 \le \xi_2 \le T\) through a one-loop approximation in the Regge slope constant \(\alpha'\) (see eq. (4.15-a) of the previous section).

In this case we have the exact result

```
\overline{G}[C(R,T)] = \exp \left\{ -\frac{1}{2\pi\alpha'} RT \right\} \times \left[ \det_{\Omega(k,r)} \left( \gamma^2(-\partial^2) \left( \frac{1}{\gamma^2} + (-\partial^2) \right) \right) \right]^{-\frac{(D-2)}{4}} . (4.33)
```

The evaluation of the fourth-order elliptic operator (with Dirichlet conditions) can be accomplished through the result

```
\left[ \det_{\Omega(k,r)} \left( \gamma^2(-\partial^2) \left( \frac{1}{\gamma^2} + (-\partial^2) \right) \right) \right]^{-\frac{(D-2)}{4}} = \left[ \left( \frac{\det^{(D-2)}}{\Omega(k,r)} ((-\partial^2)) \right) \times \left( -\frac{\det^{(D-2)}}{\Omega(k,r)} \left[ \frac{1}{\gamma^2} + (-\partial^2) \right] \right) \right] . (4.34)
```

But functional determinants have been evaluated in the literature ([7]). (See eq. ([7])). The second order massive operator has the following result

```
- \det^{(D-2)} \left[ (-\partial^2) + \frac{1}{\gamma^2} \right] = \exp \left\{ (D-2)\pi T \left( \frac{1}{6} - \frac{R}{2^2 \pi T} \right) + \left( \frac{R}{2\pi\gamma^2} \right) \ln \left( \frac{4\pi e^{-\gamma}}{R} \right) + \frac{1}{2} \left( \frac{R}{2\pi\gamma^2} \right)^4 \left( \int_0^1 dx(1-x) \sum_{n=1}^\infty \left( n^2 + x \left( \frac{R}{2\pi\gamma^2} \right)^2 \right)^{-5/2} \right) \right\} \times \left\{ \prod_{n=-\infty}^{+\infty} \left[ \left[ 1 - \exp \left( - \frac{2\pi T}{R} \sqrt{ n^2 + \left( \frac{R}{2\pi\gamma^2} \right)^2 } \right) \right] \right] \right\}^{-(D-2)} . (4.35)
```

Let us remark that \(\left(t = \frac{R}{2\pi\gamma}\right)\) (appendix B)

\(\int_0^1 dx(1-x) \left[ \frac{1}{\left(n^2 + x \left(\frac{R}{2\pi\gamma}\right)^2\right)^{3/2}} \right] = -\frac{2}{t^2} \left( \frac{1}{(n^2+t^2)^{1/2}} \right) + \frac{2n^2}{t^4(n^2+t^2)^{1/2}} + \frac{2}{t^2 n} - \frac{2}{t^4}(n^2+t^2)^{1/2}.\) (4.36)

which unfortunately leads to an – in principle – divergence on the string path integral \(\overline{G}(C_{R,T})\) for the extrinsic string. However it is possible to get a somewhat phenomenological finite result for the vacuum energy (the interquark potential) for large \(R\) (\(R \to \infty\))

\(E_{Vac}(R) = \lim_{T \to \infty} \left\{ -\frac{1}{T} \ln G(C_{(R,T)}) \right\}.\) (4.37)

The point is that for large \(R\) (\(R \to \infty\)), the Epstein sum below written has a finite asymptotic behavior (see appendix A for a detailed evaluation), \(s \in R\)

\(S_{epst}(s, a^2) := \sum_{n=1}^\infty \left( \frac{1}{(n^2+a^2)^s} \right) = \frac{1}{\Gamma(s)} \left[ \int_0^\infty du U^{s-1} \cdot e^{-U(a^2)} \left[ Tr \left\{ \begin{matrix} C^2([0,1]) \\ \{f(0)=f(1)=0\} \end{matrix} \right\} \left( e^{U\left(-\frac{d^2}{dx^2}\right)} \right) \right] \right] \sim_{a \to \infty} \left( \frac{1}{4\pi \Gamma(s)} \right) \left[ (a^2)^{-\left(s - \frac{3}{2} + 1\right)} \right].\) (4.38)

As a consequence of the finite behavior eq. (4.38), One has the asymptotic (distributional L. Schwartz sense)

\sum_{n=1}^{\infty} \frac{1}{(n^2 + x (\frac{R}{2\pi\gamma})^2)^2} \sim^{R \to \infty} \frac{1}{2(\pi)^{3/2} x (\frac{R}{2\pi\gamma})^2}. \quad (4.39)

After substituting this (formal) result on eq. (4.35), by taking into account the (regularized) integration:

\lim_{R \to \infty} \left\{ \frac{1}{2} \left( \frac{R}{2\pi\gamma^2} \right)^4 \left[ \int_0^1 dx(1-x) \left( \sum_{n=1}^{\infty} \frac{1}{(n^2 + x (\frac{R}{2\pi\gamma})^2)^{3/2}} \right) \right] \right\}
= \frac{1}{2} \left( \frac{R}{2\pi\gamma^2} \right)^4 \left[ \int_0^1 dx(1-x) \frac{1}{2\pi^{3/2} x (\frac{R}{2\pi\gamma})^2} \right]
\sim \frac{(\frac{R}{2\pi\gamma})^2}{4\pi^{3/2}} \left( \int_{\epsilon_{QCD}}^1 dx \frac{(1-x)}{x} \right)
= \frac{(\frac{R}{2\pi\gamma})^2}{4\pi^{3/2}} [-(\gamma \epsilon_{QCD}) - 1]
= - \left\{ \frac{(\gamma \epsilon_{QCD} + 1)}{16\pi^{5/2} \gamma^2} \right\} R^2. \quad (4.40)

Here \(\epsilon_{QCD}\) is the underlying cut-off on the “Feynman” parameters x (\(\epsilon_{QCD} \le x \le 1\)). It is worth remark that the regularization parameters will be absorbed in the bare extrinsic coupling constant \(\gamma^2\) (somewhat related to the \(Q.C.D(SU(\infty))\) coupling constant \(\gamma^2 = (g_o)^2([0|F^2|0]S_U(\infty))\) (see chapter 1). Namely:

\frac{1}{\gamma^2_{bare}}(\varepsilon) = \frac{1}{\gamma^2_{bare}} (\ln \epsilon_{QCD} + 1).

The contribution of this term to the phenomenological “interquark potential” on the extrinsic string theory is exactly given below (to be added to the pure Nambu-Goto term eq. (4.18).

```
V^{\text{extrinsic}}(R) = -\left(\frac{(D-2)}{6} \cdot \frac{\pi}{R}\right) + \left(\frac{(D-2)}{2} \cdot \frac{1}{\gamma_{\text{ren}}^2}\right)
\-\left(\left(\frac{(D-2)}{4\pi} \cdot \frac{1}{\gamma_{\text{ren}}^4}\right) R \cdot \ln(4\pi e^{-\gamma})\right)
+\left(\frac{(D-2)}{4\pi} \left(\frac{1}{\gamma_{\text{ren}}^4}\right) (R \ln R)\right)
+\left(\frac{(D-2)}{16\pi^{5/2}} \frac{1}{\gamma_{\text{ren}}^2} \cdot R\right).
(4.41)
```

We think that eq. (4.41) is an important result on applications of string representations for QCD, since it leads to a growing force that goes to infinite for \(R \to \infty\), confining the static color quarks charge, certainly a real “quark confinement”, opposite to the pure Nambu-Goto case with a “weak confinement” by a _constant_ force. quarks are really confined if a string for QCD holds true at the limit of large \(R\). So a QCD point particle description should only be phenomenological.

We comment also that such kind of behavior for the interquark potential is compatible with a Mandelstam Gluonic propagator of the form ([8])

```
D_m(x-y) = \frac{1}{(2\pi)^D} \int d^Dp \cdot e^{ip(x-y)} ([fg(|p|^2)]/|p|^4).
(4.42)
```

## 4.4 Studies on the perturbative evaluation of closed Scattering Amplitude in a Higher order Polyakov's Bosonic String Model

It is well known that Polyakov covariant string theory with exactly soluble Liouville two dimensional model (the famous non-critical string) has in its protocol the main hope of suppressing the tachyonic excitation of the usual Nambu-Goto string ([10], [11], [12])².

By the other side it is less known that Polyakov-Liouville effective string theory is somewhat phenomenological in the sense that it has already built in the assumption of “weak” two dimensional induced quantum gravity, since one replaces its covariant path integral measure \(D^2\rho[e^{a/2}] \equiv\)
