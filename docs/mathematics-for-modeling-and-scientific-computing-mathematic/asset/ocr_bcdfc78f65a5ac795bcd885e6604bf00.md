The consistency analysis [3.22] of the centered scheme reveals the origin of the instability and offers ideas for how to remedy it. Indeed, we can rewrite [3.22] in the following manner:

```
e_j^n = \frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} - c \frac{1}{2h} (u(t^n, x_j + h) - u(t^n, x_j - h))
= \left( \partial_t u + c \partial_x u + \frac{\Delta t}{2} \partial_{tt}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h)
= \left( \partial_t u + c \partial_x u + c^2 \frac{\Delta t}{2} \partial_{xx}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h)
```

since \(\partial_t u = -c \partial_x u\) and thus \(\partial_{tt}^2 u = -c \partial_x \partial_t u = c^2 \partial_{xx}^2 u\). In this context, the remaining term is evaluated as \(|\tilde{R}_j^n(\Delta t, h)| \le C(\Delta t^2 + h^2)\), where \(C\) depends upon the norm of \(u\) in \(C^4\). This demonstrates that scheme [3.20] defines a consistent approximation of order 2 in time and space of the PDE

```
\partial_t v + c \partial_x v + c^2 \frac{\Delta t}{2} \partial_{xx}^2 v = 0.
```

This is an “anti-diffusion” equation which is inherently unstable². For the upwind scheme, the same analysis leads to

```
e_j^n = \left( \partial_t u + c \partial_x u + \frac{\Delta t}{2} \partial_{tt}^2 u \underset{c = \partial_t u / \partial_x u}{=} -c \frac{h}{2} \partial_{xx}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h)
= \left( \partial_t u + c \partial_x u + \frac{c}{2} (c \Delta t - h) \partial_{xx}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h).
```

Under the CFL condition, the coefficient \(\delta \triangleq \frac{c}{2}(h - c \Delta t)\) is indeed positive and the scheme is consistent of order 2 in time and space with the diffusion equation

```
\partial_t v + c \partial_x v - \delta \partial_{xx}^2 v = 0.
```

In this type of argument, we can look to introduce an artificial diffusion term (in this context, we are talking about “artificial viscosity”) so as to compensate the anti-diffusive character of scheme [3.20]. We assume that the condition \(|c|\Delta t/h < 1\) is achieved. We thus choose \(\epsilon > 0\) depending on the discretization parameters, so that \(c^2 \frac{\Delta t}{2} = (c \Delta t/h) \frac{h^2}{2 \Delta t} \le \frac{h^2}{2 \Delta t} \ge \epsilon\) and we reach the modified equation

```
\partial_t \tilde{v} + c \partial_x \tilde{v} - \left( \epsilon - c^2 \frac{\Delta t}{2} \right) \partial_{xx}^2 \tilde{v} = 0.
```

2 We can convince ourselves of this by examining the Fourier transform of \(\hat{v}\) of the solution that satisfies \(\partial_t \hat{v}(t, \xi) = (ic\xi + k\xi^2)\hat{v}(t, \xi)\), with \(k = c^2 \frac{\Delta t}{2}\). It follows that \(\hat{v}(t, \xi) = \exp((ic\xi + k\xi^2)t)\hat{v}(0, \xi)\). As \(k > 0\), we deduce from this that \(\|\hat{v}(t, \cdot)\|_{L^2} = \|v(t, \cdot)\|_{L^2} \to \infty\) as \(t \to \infty\), with an exponentially fast growth.