where \(\alpha \equiv d_n / d_1\). The concave function in the last maximand is maximized when \(\beta = 1/2\) and yields the value \(\frac{(\alpha - 1)^2}{4\alpha} + 1 = \frac{(\alpha + 1)^2}{4\alpha}\), and so from (2), we have that (1) holds true. This establishes the Kantorovich inequality.

For the bound on the convergence rate we then have for any \(x \in R^n\),
\[1 - \frac{(x'x)^2}{(x'Hx)(x'H^{-1}x)} \le 1 - \frac{4\alpha}{(1+\alpha)^2} = \frac{1-2\alpha+\alpha^2}{(1+\alpha)^2} = \frac{(\alpha-1)^2}{(\alpha+1)^2},\)
which thus establishes (8.18). \(\square\)

**8.23 Author's note:** This is a good problem to assign to the students as a project exercise since it illustrates well the numerical behavior of the different algorithmic schemes of Parts a - h, revealing the effect of ill-conditioning on these various methods. Observe that the optimal solution to this problem is given by \((1, 1, ..., 1)\), of objective value equal to zero.

**8.27** Since the minimum of \(f(x + \lambda d_j)\) over \(\lambda \in R\) occurs at \(\lambda = 0\), \(\forall j = 1, ..., n\), we have that
\[\frac{d}{d\lambda} f(x + \lambda d_j) \big|_{\lambda=0} = \nabla f(x)' d_j = 0, \forall j = 1, ..., n,\)
i.e., \(D \nabla f(x) = 0\), where \(D\) is an \(n \times n\) matrix whose rows are given by \(d'_1, ..., d'_n\). Since \(d'_1, ..., d'_n\) are linearly independent, we have that \(D\) is nonsingular, which therefore implies that \(\nabla f(x) = 0\). However, this does not imply that \(f\) has a local minimum at \(x\) (for example, see Figure 4.1 with \(x = (0, 0)\), \(d_1 = (1, 0)\), and \(d_2 = (0, 1)\).

**8.28** Since \(H\) is \(n \times n\) and symmetric, it has \(n\) real eigenvalues \(\lambda_1, ..., \lambda_n\) with a corresponding set of \(n\) orthogonal (thus linearly independent) eigenvectors or characteristic vectors \(d_1, ..., d_n\), such that \(H d_i = \lambda_i d_i, \forall i = 1, ..., n\). For any \(i \neq j \in \{1, ..., n\}\), we thus have \(d'_i H d_j = \lambda_j d'_i d_j = 0\), and so \(d_1, ..., d_n\) are \(H\)-conjugate.