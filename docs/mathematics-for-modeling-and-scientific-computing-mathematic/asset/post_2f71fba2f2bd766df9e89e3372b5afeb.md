
With \(\epsilon = \frac{h^2}{2\Delta t}\), we obtain the following scheme

```
\(\frac{\bar{u}_j^{n+1} - \bar{u}_j^n}{\Delta t} = -\frac{c}{2h}(\bar{u}_{j+1}^n - \bar{u}_{j-1}^n) + \frac{1}{2}(\bar{u}_{j+1}^n - 2\bar{u}_j^n + \bar{u}_{j-1}^n).\)
```

This is the Lax-Friedrichs scheme. We can verify that the scheme is stable and consistent of order 1.

In order to properly understand the influence of the "numerical diffusion" term, we can focus on the convection-diffusion equation at a constant velocity \(c > 0\):

```
\(\partial_t u_\delta + c \partial_x u_\delta = \delta \partial_x^2 u_\delta, \quad [3.25]\)
```

where \(0 < \delta \ll 1\). In fact, we note that \(v(t, x) = u_\delta(t/\delta, x + ct/\delta)\) simply satisfies \(\partial_t v = \partial_x^2 v\), an equation for which we know the expression of the solution for fixed initial data. Thus, if \(u_\delta|_{t=0} = u_{\text{init}}\), we obtain

```
\(u_\delta(t, x) = \int_{\mathbb{R}} u_{\text{init}}(y) \exp\left(-\frac{|x-ct-y|^2}{4\delta t}\right) \frac{dy}{\sqrt{4\pi\delta t}}.\)
```

Notably, even though the initial data are discontinuous, the solution \(u_\delta\) is \(C^\infty\) for all times \(t > 0\). We recover the regularizing effect of the heat equation. Over numerical simulations, we shall indeed see the profile of the approximate solution regularizing for schemes that induce such a diffusion effect (see Figures 3.13 and 3.14). Nevertheless, we observe that

```
\(\int_{\mathbb{R}} |u_\delta(t, x) - u_{\text{init}}(x-ct)| \, dx\)
\(= \int_{\mathbb{R}} \left| \int_{\mathbb{R}} e^{-|x-ct-y|^2/(4\delta t)} (u_{\text{init}}(y) - u_{\text{init}}(x-ct)) \frac{dy}{\sqrt{4\pi\delta t}} \right| dx\)
\(\le \int_{\mathbb{R}} \int_{\mathbb{R}} |u_{\text{init}}(y) - u_{\text{init}}(x-ct)| e^{-|x-ct-y|^2/(4\delta t)} \frac{dy}{\sqrt{4\pi\delta t}} dx\)
\(\le \int_{\mathbb{R}} \int_{\mathbb{R}} |u_{\text{init}}(X - \sqrt{4\delta t}Y) - u_{\text{init}}(X)| e^{-Y^2} \frac{dY}{\sqrt{\pi}} dX\)
```

with the change in variables \(X = x - ct\) and \(Y = (x - ct - y)/\sqrt{4\delta t}\). The continuity of translations in \(L^1\) and the Lebesgue theorem allow us to conclude that, for fixed \(t\) when \(\delta\) tends towards 0, \(u_\delta(t, \cdot)\) converges in \(L^1(\mathbb{R})\) towards \(u(t, \cdot)\), the solution for the transport equation at velocity \(c\) and for the initial data \(u_{\text{init}}\).

We can go slightly further by choosing \(\epsilon\) so as to cancel the diffusion term. As a consequence, we cancel the terms of order 1 in the consistency analysis. The resulting scheme is written as

$$ \frac{\bar{u}_j^{n+1} - \bar{u}_j^n}{\Delta t} = - \frac{c}{2h}(\bar{u}_{j+1}^n - \bar{u}_{j-1}^n) + \frac{\Delta t}{2} (\frac{c}{h})^2 (\bar{u}_{j+1}^n - 2\bar{u}_j^n + \bar{u}_{j-1}^n). $$

This is the Lax-Wendroff scheme [LAX 60]. Accordingly, it is consistent of order 2 in time and space.

We compare these different schemes, given the following details:

- the simulation is conducted over the interval [0, 2], with periodic conditions;
- the velocity is constant, c = 1.37;
- the time and space steps are constant, and related by the condition \(c\Delta t = 0.9h\).

We conduct a first simulation with the initial data (see Figure 3.11)

$u_{\text{init}}(x) = 10 \exp(-100|x - 1|^2).$ [3.26]

We recall that the exact solution is known and is expressed as $u_{\text{init}}(x - ct)$.

![](img/37e215dcb7e89ca3a6f4fef860ad1174_321_0.png)

Figure 3.12 shows the solution obtained with scheme [3.20]. The solution respects neither the positivity nor the upper bound of the exact solution, with oscillations appearing and growing over time, which illustrates the numerical instability phenomenon. Figure 3.14 shows the solution obtained with different schemes in comparison with the exact solution (upwind, Lax-Friedrichs, Lax-Wendroff and the Desprès-Lagoutière schemes, the latter being a recent innovation described in [DES 01]). We observe that the maximum of the solution is poorly respected by the upwind and Lax-Friedrichs schemes, which also have the tendency of spreading the solution (the numerical solution takes significantly positive values over a larger interval than the exact solution). The solution of the Desprès-Lagoutière scheme presents a more irregular profile, with plateau forming. The solution produced by Lax-Wendroff is better. These differences diminish as the discretization is refined. Figure 3.15 allows verification of the stated orders of convergence, confirming the visually observed behavior.

![](img/37e215dcb7e89ca3a6f4fef860ad1174_322_0.png)

Figure 3.12. Simulation of the transport equation with the centered scheme (\(h = 1.34 \times 10^{-2}\): numerical solution for different times \(0 \le t \le 5\)).

NOTE 3.6.— It is tempting, on the strength of experience gained with ODEs and diffusion problems, to look to relax the stability constraint \(|c| \Delta t / h < 1\) and to construct a method that works under less restrictive conditions in the form of an implicit scheme. Thus, in the case of constant velocity \(c > 0\), we would write

```
\frac{u_j^{n+1} - u_j^n}{\Delta t} + c \frac{u_j^{n+1} - u_{j-1}^{n+1}}{h} = 0.
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_323_0.png)

Figure 3.13. Simulation of the transport equation with the upwind scheme (\(h = 1.34 \times 10^{-2}\) : numerical solution for different times \(0 \le t \le 5\)). For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_323_1.png)

Figure 3.14. Simulation of the transport equation, numerical solutions at time \(T = 0.5\) (\(h = 1.34 \times 10^{-2}\)) : exact solution (Exact), upwind scheme (UpW), Lax-Friedrichs scheme (LxF), Lax-Wendroff scheme (LxW), Després-Lagoutière scheme (SLag)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_324_0.png)

Figure 3.15. Simulation of the transport equation, evolution of the error in \(L^1\) and \(L^\infty\) norms for upwind scheme (UpW, in blue), Lax-Friedrichs scheme (LxF, in red) and Lax-Wendroff scheme (LxW, in green). The \(L^1\) norms are represented by \(\times\), and the \(L^\infty\) norms are represented by \(\circ\); for the comparison with reference to straight lines of slopes 1 and 2, respectively. For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

This scheme does indeed preserve the positivity of the solutions, as well as the \(L^\infty\) bounds. Indeed, assuming that \(0 \le u_j^n \le M\) for all \(j\) and that \(u_{j_0}^{n+1} = \min_j u_j^{n+1}\) (respectively \(u_{j_0}^{n+1} = \max_j u_j^{n+1}\)), then we have

```
0 \le u_{j_0}^n = u_{j_0}^{n+1} \left( 1 + c \frac{\Delta t}{h} \right) - c \frac{\Delta t}{h} u_{j_0-1}^{n+1} \le u_{j_0}^{n+1} \left( 1 + c \frac{\Delta t}{h} \right) - c \frac{\Delta t}{h} u_{j_0}^{n+1} = u_{j_0}^{n+1}
```

(respectively \(M \ge u_{j_0}^n \ge u_{j_0}^{n+1}\)). This scheme has been analyzed under much more general conditions in [BOY 12], and the fact that it allows, a priori, for the use of larger time intervals is an advantage that makes it useful for certain applications. However, its use is often regarded with caution for at least two reasons:

- Updating the unknown values is done by solving a linear system

```
(I + \frac{\Delta t}{h} C)U^{n+1} = U^n
```

(which is invertible since the matrix is strictly diagonally dominant). If the matrix \((I + \frac{\Delta t}{h} C)\) has a very sparse structure, its inverse \((I + \frac{\Delta t}{h} C)^{-1}\) is a full matrix. Thus, the approximation \(u_j^{n+1}\) at the point on the grid \(x_j\) involves the solution at the preceding discrete time over all points in the domain of calculation. This contradicts the principle of propagation at a finite speed of the continuous problem (the solution \(u(t^{n+1}, x_j) = u(t^n, x - c\Delta t)\) depends only on \(u(t^n, y)\) for the points \(y \in [x - c\Delta t, x]\)). More precisely, the matrix \(C\) is expressed as

![](img/37e215dcb7e89ca3a6f4fef860ad1174_325_0.png)

In fact, it is convenient to express the matrix \((\mathbb{I} + \frac{\Delta t}{h} C)\) of the linear system in the form \((1 + \frac{c\Delta t}{h})(\mathbb{I} - \lambda N)\), where \(N\) is the nilpotent matrix

![](img/37e215dcb7e89ca3a6f4fef860ad1174_325_1.png)

and \(\lambda = \frac{c\Delta t}{1 + \frac{c\Delta t}{h}}\). The calculation of the inverse thus becomes very simple; we obtain

![](img/37e215dcb7e89ca3a6f4fef860ad1174_325_2.png)
