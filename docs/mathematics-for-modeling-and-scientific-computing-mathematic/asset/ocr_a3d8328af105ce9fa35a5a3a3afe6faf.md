profile). We note that the solution exhibits a discontinuity at position \(x \simeq 1.43\). In particular, we note that the solution \(\rho(t,x)\) remains bounded; by contrast, its derivative in space \(\partial_x \rho(t,x)\) tends to become infinite at that position and time. We thus understand the fault of the analysis by characteristics: with the term on the right-hand side of [3.44] not being Lipschitzian, the hypotheses of the Cauchy-Lipschitz theorem fail and the characteristic curves cannot be defined for all \((t,x)\).

Even if we consider regular initial data, it is thus absolutely unrealistic to expect the solution of [3.43] to remain regular for all times. We must therefore work in a framework of weak solutions.

DEFINITION 3.4.- We say that a function \(\rho \in L^1_{loc}(]0, \infty[ \times \mathbb{R})\) is a *weak solution* of [3.43] associated with the initial data \(\rho_{init}\) if \(f(\rho) \in L^1_{loc}(]0, \infty[ \times \mathbb{R})\) and, for all test functions \(\varphi \in C^1_c(]0, \infty[ \times \mathbb{R})\), we have

```
-\int_0^\infty \int_{\mathbb{R}} (\rho \partial_t \phi + f(\rho) \partial_x \phi)(t,x) \, dx \, dt - \int_{\mathbb{R}} \rho_{init}(x) \varphi(0,x) \, dx = 0. \quad [3.47]
```

We note that the integrals that appear in [3.47] themselves have meaning even though \(\rho\) is potentially discontinuous. This formula comes from multiplying [3.43] by \(\varphi\) and proceeding by integration by parts. This concept thus allows us to consider discontinuous solutions of [3.43]. Actually, we can characterize the discontinuities of the solutions of [3.43]. Indeed, let us assume that \((t,x) \mapsto \rho(t,x)\) is a weak solution of [3.43], of class \(C^1\) on both sides of a curve \(\Gamma = \{(x,t) \in \mathbb{R} \times [0, \infty[, x = s(t)\}\). The function \(t \mapsto s(t)\) characterizes the propagation of the singularity. We write \(\Omega^- = \{(x,t) \in \mathbb{R} \times ]0, \infty[, x < s(t)\}\) and \(\Omega^+ = \{(x,t) \in \mathbb{R} \times [0, \infty[, x > s(t)\}\). We represent with \(\nu^\pm = (\nu_x^\pm, \nu_t^\pm)\) the vector normal to \(\Gamma\), pointing outward of \(\Omega^\pm\). More specifically, we have

```
\nu^- = \frac{1}{\sqrt{1 + |s'(t)|^2}} \begin{pmatrix} -1 \\ \dot{s}(t) \end{pmatrix}, \quad \nu^+ = -\nu^- .
```

Let \(\varphi\) be a test function whose support is strictly enclosed within \(]0, \infty[ \times \mathbb{R}\). As \(\rho\) satisfies [3.47], we have

```
0 = - \iint (\rho \partial_t \phi + f(\rho) \partial_x \phi) \, dx \, dt = - \iint_{\Omega^-} ... \, dx \, dt - \iint_{\Omega^+} ... \, dx \, dt
= \iint_{\Omega^-} (\partial_t \rho + \partial_x f(\rho)) \phi \, dx \, dt + \iint_{\Omega^+} (\partial_t \rho + \partial_x f(\rho)) \phi \, dx \, dt
- \int_{\Gamma^-} (\rho \nu_t^- + f(\rho) \nu_x^-) \phi \, d\gamma - \int_{\Gamma^+} (\rho \nu_t^+ + f(\rho) \nu_x^+) \phi \, d\gamma .
```