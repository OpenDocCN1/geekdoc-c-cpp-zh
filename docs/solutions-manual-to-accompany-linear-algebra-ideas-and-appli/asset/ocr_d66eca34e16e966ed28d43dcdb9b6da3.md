Remark. The assumption that there is a unique dominant eigenvalue \(\lambda\) implies that \(\lambda\) is real, since \(|\lambda| = |\bar{\lambda}|\).

Proof. Let the eigenvalues of \(A\) be \(\lambda_1, \dots, \lambda_m\) where \(\lambda = \lambda_1\). Since \(A\) is diagonalizable we may write

\(B = X_1 + \dots + X_m\) (8.14)

where \(AX_j = \lambda_j X_j\).

Then

\(A^k B = \lambda_1^k X_1 + \dots + \lambda_m^k X_m\)
\(\frac{A^k B}{\lambda_1^k} = X_1 + \left(\frac{\lambda_2}{\lambda_1}\right)^k X_2 + \dots + \left(\frac{\lambda_m}{\lambda_1}\right)^k X_m\)

For \(i > 1, |\lambda_i|/|\lambda_1| < 1\), and hence \(\lim_{k \to \infty} (\lambda_i/\lambda_1)^k = 0\), proving the theorem. \(\square\)

Remark. The rate of convergence of (8.13) depends upon \(|\lambda_i|/|\lambda|\) where \(\lambda_i\) is the second most dominant eigenvalue. The closer this ratio is to 1, the slower the convergence.

# Theorem 8.2 Let the notation be as in Theorem 8.1 and let \(X_1\) be as in (8.14). Then if \(X_1 \neq 0\),

\(\lim_{k \to \infty} \frac{A^k B}{|A^k B|} = Z_1\) (8.15)

where \(Z_1 = X_1 / |X_1|\). Furthermore

\(\lambda = \lim_{k \to \infty} \frac{(A^{k+1}B) \cdot (A^k B)}{(A^k B) \cdot (A^k B)}\) (8.16)

Proof. From Theorem 8.1,

\(\lim_{k \to \infty} \frac{A^k B}{|A^k B|} = \lim_{k \to \infty} \frac{A^k B}{\lambda^k |A^k B|} \lambda^k\)
\(= \lim_{k \to \infty} \frac{A^k B}{\lambda^k} \lim_{k \to \infty} |\frac{A^k B}{\lambda^k}|^{-1}\)
\(= X_1 |X_1|^{-1} = Z_1\)