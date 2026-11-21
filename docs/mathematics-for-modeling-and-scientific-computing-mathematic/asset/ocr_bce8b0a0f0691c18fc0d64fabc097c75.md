where

$$ \chi_u(v) = \begin{cases} +1 & \text{if } 0 < v < u, \\ -1 & \text{if } u < v < 0, \\ 0 & \text{otherwise.} \end{cases} $$

![](bbox=[0.203, 0.233, 0.793, 0.553])

**Figure 3.64.** Simulation of the Euler equations: Case 4 ($\Delta x = 10^{-3}$). For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

We note that

$$ \int \chi_{u(t,x)} \, dv = \int \mathbf{1}_{0 < v < u(t,x)} \, dv - \int \mathbf{1}_{u(t,x) < v < 0} \, dv = u(t,x) = \int f(t,x,v) \, dv. $$

We deduce from this the following conservation law, associated with [3.65]–[3.67]

$$ \partial_t \int f(t,x,v) \, dv + \partial_x \int a(v) f(t,x,v) \, dv = 0. $$

Indeed, this relation is obtained by simply integrating [3.65] over the variable $v$. When $\varepsilon \ll 1$, we expect that $Q(f_\varepsilon)$ tends towards 0, i.e. in the present case that