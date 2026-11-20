
We added as a mathematical hypothesis the condition that \(\psi(z, \cdot)\) is an analytical function coming from a Fourier transform of a function with compact support (a sort of “frequency” bounded limited signal - [2])

```
\(\psi(z, \vec{r}) = \mathcal{F}_{\omega \to z}^{-1}[\tilde{\psi}(\omega, \vec{r})] = \frac{1}{\sqrt{2\pi}} \int_{-\Lambda}^{\Lambda} e^{-i\omega z} \tilde{\psi}(\omega, \vec{r}) d\omega. \quad (10.25)\)
```

Here \(\Lambda\) is such that \(\text{supp } \tilde{\psi}(\omega, \cdot) \subset [-\Lambda, \Lambda]\).

The operational solution of Equation (10.24) is thus given by the mathematically well-defined expression (note now the functional equality on the Hilbert Space \(L^2(R^2)\) sense)

```
\(\tilde{\psi}(\omega, \vec{r}, \vec{r}') \stackrel{L^2(R^2)}{=} i^+ + i e^{+i\omega z'} \left\{ \vec{r} \left| \left[ \left( \frac{1}{2} \Delta - (V - \omega) \right)^{-1} \right] \right| \vec{r}' \right\}\)
\+ i e^{i\omega z'} \left\{ \int_0^\infty d\zeta \left\langle \vec{r} \left| \left( \exp \zeta \left( \frac{1}{2} \Delta - (V - \omega) \right) \right) \right| \vec{r}' \right\rangle \right\}
```

```
\(L^2(R^2) \stackrel{=}{+} i e^{i\omega z'} \left\{ \int_0^\infty d\zeta e^{-\zeta \zeta} \left[ \int_{\vec{r}(0)=\vec{r}^\prime}^{\vec{r}(\zeta)=\vec{r}} D\vec{r}[\sigma(\alpha)] \right. \right.\)
\(\left. \times \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{r}}{d\sigma}(\sigma) \right)^2 d\sigma \right) \right.\)
\(\left. \times \exp \left( -\int_0^\zeta V(\vec{r}(\sigma)) d\sigma \right) \right] \right\} \quad (10.26)\)
```

In the depth dependent notation, we re-write Equation (10.26) in the more invariant form

```
\(\psi[(z, \vec{r}), (z', \vec{r}')]\)
\(= i \frac{1}{\sqrt{2\pi}} \left\{ \int_{-\Lambda}^{\Lambda} d\omega e^{-i\omega(z-z')} \left[ \int_0^\infty d\zeta e^{+i\omega\zeta} \right. \right.\)
\(\left. \times \left( \int_{\vec{r}(0)=\vec{r}^\prime}^{\vec{r}(\zeta)=\vec{r}} D\vec{r}[\sigma(\alpha)] \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{r}}{d\sigma} \right)^2 (\sigma) d\sigma \right) \right. \right.\)
\(\left. \left. \times \exp \left( -\int_0^\zeta V[\vec{r}(\sigma)] d\sigma \right) \right] \right] \right\}. \quad (10.27)\)
```

Since the cut-off $\Lambda$ is a finite number, one can apply the Fubini theorem for exchange the $(\omega, \zeta)$ integrations and obtaining thus the more invariant mathematically rigorous path integral representation for at least with $V(\vec{r}) \in L^2(R^2) + L^\infty(R^2)$.

Now if one takes formally the limit of cut-off removing of $\Lambda \to \infty$, one could obtain the complete Feynman-Kac path integral representation below written.

$$
\lim_{\Lambda \to \infty} \left[ -\frac{1}{\sqrt{2\pi}} \left( \frac{e^{-\Lambda \zeta} e^{-i\Lambda \omega} (1 - e^{2\Lambda \zeta} e^{2i\Lambda \omega})}{(\zeta + i\omega)} \right) \right] := D^{(\mathbb{C})}(\delta((z - z') + i\zeta) . \quad (10.28-a)
$$

It yields thus

$$
\psi((z, \vec{\tau}), (z', \vec{\tau}')) = +i \left\{ \int_0^\infty d\zeta \, \delta((z - z') + i\zeta) \right. \times \left[ \int_{\vec{\pi}(0)=\vec{r}'}^{\vec{\pi}(\zeta)=\vec{r}} D^F[\vec{\pi}(\sigma)] \exp \left( -\frac{1}{2} \int_0^\zeta (\frac{d\vec{r}}{d\sigma})^2(\sigma) d\sigma \right) \right. \times \left. \exp \left( -\int_0^\zeta V[\vec{\pi}(\sigma)] d\sigma \right) \right] \right\}. \quad (10.28-b)
$$

If we now introduce a formal parametrization path purely imaginary $\sigma$-time (resulting on the so called Feynman "quantum" paths!) through the mathematical formal relationship

$$
\bar{R}(\sigma) := \bar{\pi}(-i\sigma) \quad (10.29)
$$

one gets the usual operational symbolic Feynman path integral, where we have re-introduced the $K$-parameter (see the paraxial Equation (10.22))

```
\psi((z, \vec{\tau}); (z', \vec{\tau}')) = \int_{\vec{\pi}(iz)=\vec{r}'}^{\vec{\pi}(iz)=r''} D^F[\vec{\pi}(\sigma)] \exp \left( -\frac{1}{2} \int_{iz'}^{iz} (\frac{d\vec{r}}{d\sigma})^2(\sigma) d\sigma \right) \times \exp \left( -\int_{iz'}^{iz} V[\vec{\pi}(\sigma)] d\sigma \right) = \int_{\bar{R}(\zeta)=\vec{r}'}^{\bar{R}(\zeta)=\vec{r}} D^F[\bar{R}(\sigma)]
\times \exp \left( +iK \int_{z'}^z \frac{1}{2} \left( \frac{d\vec{R}(\sigma)}{d\sigma} \right)^2 d\sigma \right)
\times \exp \left( -iK \int_{z'}^z V(R(\sigma)) d\sigma \right) . (10.30)
```

For a depth-dependent full case of the potential \(V(\vec{r}, x)\), one should just follow R.P. Feynman by introducing the z-ordered product inside the Feynman-Kac path integral Equation (10.28)

```
\psi((z, \vec{\sigma}); (z', \vec{\sigma}')) = +i \left[ \int_0^\infty d\zeta \delta((z - z') + i\zeta) \right.
\times \int_{\vec{R}(0) = \rho'}^{\vec{R}(\zeta) = \rho} D^F[\vec{R}(\sigma)] \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{r}}{d\sigma} \right)^2 (\sigma) d\sigma \right)
\times T_\sigma \left\{ \exp \left( - \int_0^\zeta V(\vec{R}(\sigma)) d\sigma \right) \right\} \right] . (10.31)
```

Or in the usual symbolic Feynman path integral notation of Equation (10.30)

```
\psi((z, \vec{\sigma}); (z', \vec{\sigma}'))
= \{ \int_{\vec{R}(z) = \rho'}^{\vec{R}(z) = \rho''} D^F[\vec{R}(\sigma)] \exp \left( +iK \int_{z'}^z \frac{1}{2} \left( \frac{d\vec{R}(\sigma)}{d\sigma} \right)^2 d\sigma \right)
\times T_\sigma \left( \exp \left( -iK \int_{z'}^z V(R(\sigma), \vec{\sigma}) d\sigma \right) \right) . (10.32)
```

Here \(T_\sigma(...)\) means the \(\vec{\sigma}\)-ordered product operation.\(^2\)

\(^2\)At this point the reader should not forget that the purely symbolic Feynman path integral is just a formal string of symbols for the real mathematically meaningful object Equation (10.28-b).

As a pedagogical comment, let us highlight the rigorous mathematical proof of the cut-off removing of \(\Lambda \to \infty\).

In the rigorous mathematical notation of ref.[1] in terms of Wiener path integrals, we define the positive quadratic form in \(L^2(R^2)\)

```
\langle f, Q_\lambda^{2-z} g \rangle L^2(R^2)
:= \frac{1}{\sqrt{2\pi}} \{ \int_{-\Lambda}^\Lambda d\omega e^{-i\omega(z-z')} \times \int d\zeta e^{i\omega\zeta}
```

```
x \left[ \int d^W_{\mu} \overline{\mu}[\vec{\sigma}(f)] \hat{f}(\vec{\sigma}(f)) \right. \left. \exp \left( - \int_0^\zeta V(\vec{\tau}(\sigma)) d\sigma \right) g(\vec{\tau}(\zeta)) \right] \}, \quad (10.33)
```

One can show that \(Q^{\infty}_{z=-z'}\) is a closable semi-bounded quadratic form. As a consequence there is a set of self-adjoint operators \(\mathcal{H}^{(\Lambda)}\) such that

```
(f, Q^{\Lambda}_{z=-z'})g)_{L^2(R^2)} = (f, \exp(-(z-z')\mathcal{H}^{(\Lambda)})g)_{L^2(R^2)}.
```

By proceeding further, one can show that \(\mathcal{H}^{(\Lambda)}\) converges to a unique self-adjoint operator \(\mathcal{H}^{(\infty)}\) in the strong resolvent sense. Now one can see that the Feynman path integral is the famous E. Nelson path integral representation (see second reference in [1]) for the usual Stone Unitary group generated by \(\mathcal{H}^{(\infty)}\)

```
(f, Q^{\infty}_{z=-z'})g)_{L^2(R^2)} = \text{Equation (10.30)}. \quad (10.34)
```

As a final comment, somewhat oriented to Monte-Carlo (stochastic evaluations) of our proposed Feynman-Kac path integrals representation above written, it is worth remark that by defining a pre-potential \(W(x)\), such that it satisfies the first order eikonal partial differential equation

```
\sum_{t=1}^N \left( \frac{\partial \Phi}{\partial x^t} \frac{\partial \Phi}{\partial x^t} \right) = V(x) \quad (10.35)
```

where \(V(x)\) is a given potential function on \(C^1(R^N)\), then we have that the solution of the system of ordinary differential stochastic Stratonovich equations ([4], [7]) [note that all Feynman-Kac path integrals should be associated to the stochastic Stratonovich calculus through calculus the famous Feynman mid-point rule]

```
d_{Strat}X^t(t) = \frac{\partial \Phi}{\partial x^t}(X^t(t))dt + \overbrace{d\vec{W}^t}^{R^N\text{-Brownian drift}} \\ X'(0) = x^i \quad (10.36)
```

defines a diffusion process with (time-invariant) transition density explicitly given by the following Feynman-Wiener path integral ([4], [5])

```
p((x',0), (y',t)) = \exp(\Phi(x) - \Phi(y)) \\ \times \left\{ \int_{X'(0)=x'}^{X'(t)=y'} \mathcal{D}^F[X'(\sigma)] \exp \left[ -\frac{1}{2} \int_0^t \left( \frac{dX'}{d\sigma} \right)^2 d\sigma - \int_0^t V(X'(\sigma)) d\sigma \right] \right\}. \quad (10.37)
```
