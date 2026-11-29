are the basis functions of the curve and $G_k(u)$ is a Gaussian of height 1 and standard deviation $\sigma$ centered at $u_k$:

```
$G_k(u) = \exp \left\{ -\frac{(u - u_k)^2}{2\sigma^2} \right\}$. $(4.25)$
```

$u_k = k$ is the $k$th node of the curve, for $k = 0, \dots, n-1$. The nodes of a curve are the parameter values at which the curve approximates the pixels along the contour; $\sigma$ is the smoothness parameter. By increasing it, the curve becomes smoother, reducing more digital noise, and by decreasing it, the curve gets closer to the contour, reproducing more details along the contour.

The aforementioned equations are for an open curve. For a closed curve, Eq. (4.25) should be replaced with

```
$G_k(u) = \sum_{j=-\infty}^{j=\infty} \exp \left\{ -\frac{[u - (u_k + jn)]^2}{2\sigma^2} \right\}$. $(4.26)$
```

Since a Gaussian approaches 0 exponentially away from its center point, in practice, instead of $\infty$ in Eq. (4.26), a small number such as 1 is sufficient. The addition of $n$ to $u_k$ or subtraction of $n$ from $u_k$ ensures that, at the point where the curve closes, the Gaussians extend over the closing point, producing a continuous and smooth curve. Note that for an open RaG curve, parameter $n$ varies between 0 and $n-1$, while for a closed curve, it varies between 0 and $n$ with the curve points at $u = 0$ and $u = n$ coinciding and producing a closed curve. Open and closed RaG curves are infinitely differentiable, so they have a very high degree of continuity everywhere.

The tangent direction $\phi$ at a curve point with parameter $u$ is computed from

```
$\begin{aligned} \phi(u) &= \arctan \frac{dy(u)}{dx(u)}, \ &= \arctan \frac{dy(u)/du}{dx(u)/du}. \end{aligned}$ $(4.27)$
```

```
$(4.28)$
```

Since

```
$\frac{dx(u)}{du} = \frac{x(u + \delta u) - x(u)}{\delta u}|_{\delta u = 0},$ $(4.29)$
```

to estimate $dx(u)/du$, $x(u)$ is calculated at two very close values of $u$ and their difference is divided by the difference in their $u$ values. That is, $dx(u)/du$ is estimated from

```
$\frac{x(u + \delta u) - x(u - \delta u)}{2\delta u},$ $(4.30)$
```

Similarly $dy(u)/du$ is estimated from

```
$\frac{y(u + \delta u) - y(u - \delta u)}{2\delta u},$ $(4.31)$
```