to yield an expression in terms of the function and its derivative for \(x_{k+1}\), i.e., Newton's method,

```
\(x_{k+1} = x_k - \frac{f(x_k)}{f'(x_k)}\) (22.11)
```

for \(k = 0, 1, 2, \dots\), given that \(f'(x_k) \neq 0\) [3]. The convergence of Newton's method is dependent on the choice of the initial root \(x_0\); if \(x_0\) is too far away from the actual root \(x_r\), then the method may not converge, or if the tangent lines to the curve result in an oscillation between consecutive values of \(x_k\), then the method may enter an infinite cycle and not progress to the root.

Newton's method, as Fisher [3] indicates, may also be generalized to \(n\) dimensions. A linear approximation to \(F(x)\), e.g., using a Taylor series expansion about \(x_k\), is

```
\(F(x) \cong F(x_k) + J_F(x_k)(x - x_k)\) (22.12)
```

where \(J_F(x)\) is the Jacobian matrix of \(F(x)\) at \(x\), consisting of the first partial derivatives \(\partial F/\partial x_j\) that are assumed to exist, where \(i, j \in [1, n]\). In a similar manner to the scalar case, if at \(x_{k+1}\), \(F(x_{k+1}) = \mathbf{0}\), then Newton's method in \(n\) dimensions is

```
\(J_F(x_k)(x_{k+1} - x_k) = -F(x_k)\) (22.13)
```

This is a linear system of the form \(Aq = b\), where \(A = J_F(x_k)\), \(q = (x_{k+1} - x_k)\), and \(b = -F(x_k)\), and consists of \(n\) equations in \(n\) unknowns and may be solved for \(x_{k+1} = q + x_k\), since the initial value, a guess \(x|_{k=0,up}\), is known and \(q = A^{-1}b\).

# 22.3.2 COMPUTING A LINEAR SYSTEM WITH A NONLINEAR METHOD

A linear system may be structured in the form of (22.3) and computed for the unknowns as in (22.4). However, a nonlinear system structured in the form of (22.7) is computed using an iterative method as presented by (22.11) and (22.13) for the scalar and vector cases, respectively. Here, an example is provided that shows if the solution to be computed is linear and a general nonlinear iterative-based method is used, then the solution \(x\) of \(F(x) = \mathbf{0}\) (22.7), will converge in one Newton iteration.

Consider the model depicted in Figure 22.1 with the corresponding equation

```
\(\begin{bmatrix} x_0 \\ x_1 \\ x_2 \\ x_3 \end{bmatrix} = \begin{bmatrix} f_0(t) \\ f_1(x) \\ f_2(x) \\ f_3(x) \end{bmatrix} = \begin{bmatrix} x_0 \\ x_1 \\ x_2 \\ x_3 \end{bmatrix} = \begin{bmatrix} mt + c \\ -x_0 + x_3 \\ k_2 x_1 \\ k_3 x_2 \end{bmatrix} = x - f(x) = F(x) = \mathbf{0}\) (22.14)
```

where the function \(f_0(t)\) is linear in time \(t\) with gradient \(m\) and \(f_0(0) = c\) (the vector \(x\) is strictly a function of time, but for ease of comparison with the development mentioned earlier, \(t\) is omitted for Equations 22.14 through 22.16) and the Jacobian of the function \(F(x)\) at \(x = x_k\) is

```
\(J_F(x_k) = \begin{bmatrix} 1 & 0 & 0 & 0 \\ -1 & 1 & 0 & -1 \\ 0 & -k_2 & 1 & 0 \\ 0 & 0 & -k_3 & 1 \end{bmatrix}\)
```