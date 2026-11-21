This approach motivates the design of a scheme based on the upwind discretization of the transport equations satisfied by $w_{\pm}$, at positive/negative speeds. Specifically, we set

```
$w_{+j}^{n+1} = w_{+j}^n - \frac{c\Delta t}{\Delta x}(w_{+j}^n - w_{+j-1}^n),$

$w_{-j}^{n+1} = w_{-j}^n + \frac{c\Delta t}{\Delta x}(w_{-j+1}^n - w_{-j}^n).$
```

Thus, the corresponding scheme for $u, v$ takes the following form

```
$u_j^{n+1} = (u_{+j}^{n+1} + u_{-j}^{n+1})/2$

$= u_j^n - \frac{c\Delta t}{2\Delta x}(v_{j+1}^n - v_{j-1}^n) + \frac{c\Delta t}{2\Delta x}(u_{j+1}^n - 2u_j^n + u_{j-1}^n)$

$v_j^{n+1} = (w_{+j}^{n+1} - w_{-j}^{n+1})/2$

$= v_j^n - \frac{c\Delta t}{2\Delta x}(u_{j+1}^n - u_{j-1}^n) + \frac{c\Delta t}{2\Delta x}(v_{j+1}^n - 2v_j^n + v_{j-1}^n).$
```

We thus recover a scheme of the Lax-Friedrichs type, with a centered finite difference to approximate the spatial derivative $\partial_x$ and the addition of a numerical diffusion of order $\Delta x$. A comparison with the finite difference scheme is given in Figure 3.40: exact and FD solutions are practically indistinguishable, but the Lax-Friedrichs scheme displays a stronger numerical diffusion (underestimation of the extrema and spreading of the solution).

# 3.4. Nonlinear problems: conservation laws

# 3.4.1. Scalar conservation laws

Evidently, the numerical simulation of the linear transport equation with constant coefficients is of limited interest in itself, since we know the exact solution! The motivation for the discussion put forward in section 3.2.4 is precisely because we have a simple explicit expression for the solution, on the one hand, to build up an intuition for constructing reliable methods, and, on the other hand, to lay down a theoretical basis and put in place tools for analysis of the numerical schemes. We can then extend this outlook for nonlinear situations, which are more relevant. We start by focusing on the case where the unknown $u$ is a function with scalar values.

# 3.4.1.1. Elements of analysis

The remarkable fact arising from the analysis of solutions of conservation laws is the potential for singularities to appear in finite time: even if the initial data are infinitely smooth, the solution can become discontinuous in finite time. This