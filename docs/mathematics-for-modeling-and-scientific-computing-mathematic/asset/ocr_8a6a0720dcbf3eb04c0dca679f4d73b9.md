![](bbox=[0.22, 0.09, 0.79, 0.41])

Figure 3.15. Simulation of the transport equation, evolution of the error in $L^1$ and $L^\infty$ norms for upwind scheme (UpW, in blue), Lax-Friedrichs scheme (LxF, in red) and Lax-Wendroff scheme (LxW, in green). The $L^1$ norms are represented by $\times$, and the $L^\infty$ norms are represented by $\circ$; for the comparison with reference to straight lines of slopes 1 and 2, respectively. For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

This scheme does indeed preserve the positivity of the solutions, as well as the $L^\infty$ bounds. Indeed, assuming that $0 \le u_j^n \le M$ for all $j$ and that $u_{j_0}^{n+1} = \min_j u_j^{n+1}$ (respectively $u_{j_0}^{n+1} = \max_j u_j^{n+1}$), then we have

```
0 \le u_{j_0}^n = u_{j_0}^{n+1} \left( 1 + c \frac{\Delta t}{h} \right) - c \frac{\Delta t}{h} u_{j_0-1}^{n+1} \le u_{j_0}^{n+1} \left( 1 + c \frac{\Delta t}{h} \right) - c \frac{\Delta t}{h} u_{j_0}^{n+1} = u_{j_0}^{n+1}
```

(respectively $M \ge u_{j_0}^n \ge u_{j_0}^{n+1}$). This scheme has been analyzed under much more general conditions in [BOY 12], and the fact that it allows, a priori, for the use of larger time intervals is an advantage that makes it useful for certain applications. However, its use is often regarded with caution for at least two reasons:

+   - Updating the unknown values is done by solving a linear system

```
(I + \frac{\Delta t}{h} C)U^{n+1} = U^n
```

(which is invertible since the matrix is strictly diagonally dominant). If the matrix $(I + \frac{\Delta t}{h} C)$ has a very sparse structure, its inverse $(I + \frac{\Delta t}{h} C)^{-1}$ is a full matrix. Thus, the approximation $u_j^{n+1}$ at the point on the grid $x_j$ involves the solution at the preceding