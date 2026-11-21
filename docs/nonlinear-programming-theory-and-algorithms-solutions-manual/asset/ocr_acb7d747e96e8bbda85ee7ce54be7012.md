It can be easily verified that if \( d_j = d^*_j, j,...,n \), then

```
\( u_j = 0 \text{ if } j \in I \)
\( u_j = -\nabla_j \text{ if } j \notin I \text{ and } \nabla_j < 0 \)
\( u_j = \nabla_j \text{ if } j \notin I \text{ and } \nabla_j \ge 0 \)
\( w = \frac{1}{2} \left( \sum_{j \in I} \nabla_j^2 \right)^{1/2} \)
```

satisfies the KKT system for this problem. Therefore, \( d^* \) is a KKT point for the direction-finding problem. Furthermore, the objective function in this problem is linear and all the constraint functions are convex. Therefore, by Theorem 4.3.8, we can assert that \( d^* \) is an optimal solution. \(\square\)

c. Note that \( \nabla f(x) = \begin{bmatrix} 6x_1 - 2x_2 - 4 \\ -2x_1 + 8x_2 - 3 \end{bmatrix} \), and the Hessian is \( H = \begin{bmatrix} 6 & -2 \\ -2 & 8 \end{bmatrix} \), which is positive definite. Hence, \( f \) is strictly convex. In the computations below, for notational convenience, all vectors are given as row vectors. The method in Part (a) produces the following results:

# Iteration 1.

```
\( x^1 = [-2 \quad -3], \nabla f(x^1) = [-10 \quad -23], f(x^1) = 53 \)
\( d^1 = [1 \quad 1], \lambda_1 = \min\{\frac{33}{10}, 2\} = 2. \)
```

# Iteration 2.

```
\( x^2 = [0 \quad -1], \nabla f(x^2) = [-2 \quad -11], f(x^2) = 7 \)
\( d^2 = [0 \quad 1], \lambda_2 = \min\{\frac{11}{8}, 2\} = 11/8. \)
```

# Iteration 3.

```
\( x^3 = [0 \quad 3/8], \nabla f(x^3) = [-19/4 \quad 0], f(x^3) = -9/16, \)
```