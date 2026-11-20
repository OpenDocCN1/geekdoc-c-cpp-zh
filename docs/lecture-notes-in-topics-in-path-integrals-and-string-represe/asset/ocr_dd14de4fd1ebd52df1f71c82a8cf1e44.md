$U(x, 0) = f(x)$

$U_t(x, 0) = h(x)$ (10.6)

Here the spatially slowly variable wave field velocity is supposed to be given by the continuous bounded function on $R^N$: $\frac{1}{C^2(x)} = \frac{1}{C_0^2 q(x)}$, with $C_0$ denoting a reference wave velocity medium and $1/q(x) := \frac{C^2(x)}{C_0^2(x)} := 1 + \varepsilon \left(\frac{C^2(x)}{C_0^2}\right)$ here $\varepsilon << 1$ with $C^2(x)$ denoting the "perturbation" wave field velocity ($C^2(x) = C_0^2 + \varepsilon C^2(x)$).

Since we are now on the context of Banach Spaces $C_0(R^N)$, one should naturally consider the Laplace transformed problem in relation to the time (and leading thus to time forward wave propagations automatically). It is possible to show rigorously that any causal solution of the Cauchy problem Equation (10.6) $U(0, t)$ is of exponential order in time.

$\tilde{U}(x, s) = \int_0^\infty e^{-st} U(x, t) \, dt.$ (10.7)

$\frac{s^2}{q(x)}\tilde{U}(x, s) = \frac{C_0^2}{2}\Delta \tilde{U}(x, s) + \frac{s}{q(x)}f(x) + \frac{h(x)}{q(x)} + C_0^2 \tilde{F}(x, s).$ (10.8)

Let us now note that $-\frac{C_0^2}{2}\Delta + \frac{s^2}{q(x)}$ generates a contractive semigroup on $C_0(R^N)$, with the frequency $s$ being a real number. As a consequence of the above displayed remarks, one has the following operatorial Feynman-Kac path integral representation

$\tilde{G}(x, y; s) := \left(\frac{s^2}{q(x)} - \frac{C_0^2}{2}\Delta\right)^{-1}(x, y)$
\(\stackrel{\text{pointwise}}{=} \int_0^\infty d\zeta \left\langle x \left| \exp \left[ -\zeta \left( \frac{s^2}{q(x)} - \frac{C_0^2}{2}\Delta \right) \right] \right| y \right\rangle\)
\(\stackrel{\text{pointwise}}{=} \int_0^\infty d\zeta \left\{ \int_{\vec{X}(0)=y}^{\vec{X}(\zeta)=x} D^F[\vec{X}(\sigma)] \exp \left( -\frac{1}{2C_0^2} \int_0^\zeta \left( \frac{d}{d\sigma} \vec{X}(\sigma) \right)^2 d\sigma \right) \right.\)
\(\left. \exp \left( -s^2 \int_0^\zeta \frac{d\sigma}{q(\vec{X}(\sigma))} \right) \right\}\) (10.9)

The above written Feynman-Kac path integral is the result we are looking for as a first step of our study. Note that the complete expression for