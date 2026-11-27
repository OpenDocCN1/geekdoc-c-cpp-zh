$F(y^2 + \lambda d^2)$ over $\lambda \ge 0$. Solving $\frac{d}{d\lambda}F(y^2 + \lambda d^2) = 0$ yields
\(\lambda_2 = 0.0250452\), which gives $y^3 = y^2 + \lambda_2 d^2 = \begin{bmatrix} 1.9047622 \\ 1.9047622 \end{bmatrix}$.
This completes one loop of the algorithm, and we get $x^2 = \begin{bmatrix} 1.9047622 \\ 1.9047622 \end{bmatrix}$, reset $y^1 \equiv x^2$ and repeat. Continuing in this fashion, we find an $\epsilon$-optimal solution to Problem PP within some tolerance $\epsilon > 0$ based on terminating the procedure when $\|\nabla F(y^j)\| < \epsilon$ for some iterate $j$, where the true optimum is given by $\begin{bmatrix} 1.9047619 \\ 1.9047619 \end{bmatrix}$.

# 8.51 a.

Note that the points $\{x_i, x_i + d_j \text{ for } j=1,...,n\}$ define vertices of a simplex if they are affinely independent, i.e., if $d_1,...,d_n$ are linearly independent. To show this, consider the system of linear equations defined by $\sum_{j=1}^n d_j \lambda_j = 0$. This yields

\(a\lambda_i + \sum_{j \neq i} b\lambda_j = 0, \forall i=1,...,n.\) (1)

Performing row operations on (1) by subtracting the $(i+1)^{th}$ equation from the $i^{th}$ equation for $i=1,...,n-1$ yields the following equivalent system of equations:

\((a-b)\lambda_i + (b-a)\lambda_{i+1} = 0, \forall i=1,...,n-1\) (2)
\(b \sum_{j=1}^n \lambda_j + a\lambda_n = 0.\) (3)

Since $(a-b) = c/\sqrt{2} > 0$, Equation (2) yields $\lambda_1 = \lambda_2 = \cdots = \lambda_n$, which when substituted into (3) implies that $\lambda_1 = \lambda_2 = \cdots = \lambda_n = 0$. Hence, $d_1,...,d_n$ are linearly independent.

Furthermore, observe that

\(\|d_j\|^2 = a^2 + (n-1)b^2 = \frac{c^2}{2n^2}[\sqrt{n+1+n-1}]^2 +\)