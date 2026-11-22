Substituting Eqs. (30.12) and (30.13) into Eq. (30.1) and collecting terms gives

```
-\lambda T_{i-1}^{t+1} + 2(1+\lambda)T_i^{t+1} - \lambda T_{i+1}^{t+1} = \lambda T_{i-1}^t + 2(1-\lambda)T_i^t + \lambda T_{i+1}^t
```

where \(\lambda = k \Delta t / (\Delta x)^2\). As was the case with the simple implicit approach, boundary conditions of \(T_0^{t+1} = f_0(t^{t+1})\) and \(T_{m+1}^{t+1} = f_{m+1}(t^{t+1})\) can be prescribed to derive versions of Eq. (30.14) for the first and the last interior nodes. For the first interior node

```
2(1+\lambda)T_1^{t+1} - \lambda T_2^{t+1} = \lambda f_0(t^t) + 2(1-\lambda)T_1^t + \lambda T_2^t + \lambda f_0(t^{t+1})
```

and for the last interior node,

```
-\lambda T_{m-1}^{t+1} + 2(1+\lambda)T_m^{t+1} = \lambda f_{m+1}(t^t) + 2(1-\lambda)T_m^t + \lambda T_{m-1}^t + \lambda f_{m+1}(t^{t+1})
```

Although Eqs. (30.14) through (30.16) are slightly more complicated than Eqs. (30.8), (30.10), and (30.11), they are also tridiagonal and, therefore, efficient to solve.

# EXAMPLE 30.3 Crank-Nicolson Solution to the Heat-Conduction Equation

# Problem Statement.

Use the Crank-Nicolson method to solve the same problem as in Examples 30.1 and 30.2.

# Solution.

Equations (30.14) through (30.16) can be employed to generate the following tridiagonal set of equations:

```
[\begin{bmatrix} 2.04175 & -0.020875 & 0 & 0 \\ -0.020875 & 2.04175 & -0.020875 & 0 \\ 0 & -0.020875 & 2.04175 & -0.020875 \\ 0 & 0 & -0.020875 & 2.04175 \end{bmatrix}] \begin{Bmatrix} T_1^1 \\ T_2^1 \\ T_3^1 \\ T_4^1 \end{Bmatrix} = \begin{Bmatrix} 4.175 \\ 0 \\ 0 \\ 2.0875 \end{Bmatrix}
```

which can be solved for the temperatures at t = 0.1 s :

```
T_1^1 = 2.0450
T_2^1 = 0.2010
T_3^1 = 0.0107
T_4^1 = 1.0225
```

To solve for the temperatures at t = 0.2 s, the right-hand-side vector must be changed to

```
\begin{Bmatrix} 8.1801 \\ 0.0841 \\ 0.0427 \\ 4.0901 \end{Bmatrix}
```

The simultaneous equations can then be solved for

```
T_1^2 = 4.0073
T_2^2 = 0.0826
T_3^2 = 0.0422
T_4^2 = 2.0036
```