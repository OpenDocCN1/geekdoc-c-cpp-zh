# Iteration

In Example 5.2 on page 273 we computed $A^{10}B$, where

$A = \begin{bmatrix} 3 & 1 \ 1 & 3 \end{bmatrix}, \quad B = \begin{bmatrix} 1 \ 2 \end{bmatrix}$

finding

$A^{10}B = [1572352, 1573376]^t$

It is striking that the two components of the answer are almost equal. It is easy to understand why. We saw that $[1, 1]^t$ and $[1, -1]^t$ are eigenvectors of $A$ corresponding to the eigenvalues 4 and 2, respectively. Since

$[1, 2]^t = \frac{3}{2}[1, 1]^t + \frac{1}{2}[1, -1]^t$

we see that

$A^k B = \frac{3(4^k)}{2}[1, 1]^t - \frac{2^k}{2}[1, -1]^t$

\(\frac{A^k B}{4^k} = \frac{3}{2}[1, 1]^t - \frac{2^k}{(2(4^k))}[1, -1]^t\)

(See formula (5.5) on page 275.) Hence

$\lim_{k \to \infty} \frac{A^k B}{4^k} = \frac{3}{2}[1, 1]^t$

showing that we approach a multiple of $[1, 1]^t$ This particular eigenvector is singled out because 4 is an eigenvalue with largest absolute value—a “dominant eigenvalue.”

**Definition 8.4** Let $A$ be an $n \times n$ matrix with eigenvalues $\lambda_1, \dots, \lambda_m$. Then $\lambda_i$ is said to be dominant if $|\lambda_i| \ge |\lambda_j|$ for all $j$. We say that $\lambda_i$ is subordinate if $|\lambda_i| \le |\lambda_j|$ for all $j$.

In general, we have the following theorem:

**Theorem 8.1** Suppose that $A$ is an $n \times n$ diagonalizable matrix having a unique dominant eigenvalue $\lambda$. Then for all $B \in \mathbb{R}^n$

$\lim_{k \to \infty} \frac{A^k B}{\lambda^k} = X_1 \quad (8.13)$

exists and, if nonzero, is a $\lambda$-eigenvector of $A$.