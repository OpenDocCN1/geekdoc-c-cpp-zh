It is easy to check that $A$ is an affine subspace of $\mathbb{R}^3$ and that the associated linear subspace is $S = \{(y_1, y_2, y_3) : y_1 + 2y_2 + 3y_3 = 0\}$. Since $f$ is polynomial, it is infinitely differentiable and its gradient and Hessian matrix are given by

\(\nabla f(x) = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} \text{ and } Hf(x) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}.\)

The function $f$ is then strictly convex in $\mathbb{R}^3$ (see Exercise 7.2 of Chapter 3). By Corollary 1(ii), all minima $x = (x_1, x_2, x_3)$ of $f$ with respect to $A$ (if they exist) are characterized by

\(x_1 + 2x_2 + 3x_3 = 4\)
and
\(\begin{cases} \nabla y = (y_1, y_2, y_3) \text{ such that } y_1 + 2y_2 + 3y_3 = 0 \\ \nabla f(x) = y = x_1 y_1 + x_2 y_2 + x_3 y_3 = 0. \end{cases}\)

By eliminating $x_3$ and $y_3$, those conditions become

\(\forall y_1, y_2 \in \mathbb{R}, \quad x_1 y_1 + x_2 y_2 + \frac{1}{9}(4 - x_1 - 2x_2)(-y_1 - 2y_2) = 0.\)

By factoring, we get

\(\forall y_1, y_2 \in \mathbb{R}, \quad [x_1 - \frac{1}{9}(4 - x_1 - 2x_2)] y_1 + [x_2 - \frac{2}{9}(4 - x_1 - 2x_2)] y_2 = 0\)
\(\Rightarrow x_1 - \frac{1}{9}(4 - x_1 - 2x_2) = 0 \text{ and } x_2 - \frac{2}{9}(4 - x_1 - 2x_2) = 0\)
\(\Rightarrow x_1 - \frac{4}{9} + \frac{1}{9}x_1 + \frac{2}{9}x_2 = 0 \text{ and } x_2 - \frac{8}{9} + \frac{2}{9}x_1 + \frac{4}{9}x_2 = 0\)
\(\Rightarrow -2 + 5x_1 + x_2 = 0 \text{ and } -8 + 2x_1 + 13x_2 = 0\)
\(\Rightarrow x_1 = \frac{2}{7}, \quad x_2 = \frac{4}{7}, \quad x_3 = \frac{6}{7}.\)

**Example 3.3** ($U = C$, a closed convex cone in 0). Consider the objective function $f$ and the cone $C$:

\(f(x) \stackrel{\text{def}}{=} x_1^2 + 4x_2^2 - x_1 - x_2\) (3.17)

\(C \stackrel{\text{def}}{=} \{(x_1, x_2) \in \mathbb{R}^2 : x_1 \ge 0 \text{ and } x_2 \ge 0\}.\) (3.18)

Since $f$ is polynomial, it is infinitely differentiable and its gradient and Hessian matrix are given by

\(\nabla f(x) = \begin{bmatrix} 4x_1 - 1 \\ 8x_2 - 1 \end{bmatrix} \text{ and } Hf(x) = \begin{bmatrix} 4 & 0 \\ 0 & 8 \end{bmatrix}.\) (3.19)

The function $f$ is then strictly convex on $\mathbb{R}^2$. It is readily seen that the set $C$ is a closed convex cone in 0. Then by Corollary 1(iii),

\(x_1 \ge 0, \quad x_2 \ge 0\) (3.20)
\((4x_1 - 1)x_1 + (8x_2 - 1)x_2 = 0\) (3.21)
\(\forall y_1 \ge 0, \forall y_2 \ge 0, \quad (4x_1 - 1)y_1 + (8x_2 - 1)y_2 \ge 0.\) (3.22)