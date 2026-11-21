because \(\nabla f(y^*) = Hy^* + c = 0\), and so, \(H(y_{j+1} - y^*) = c + Hy_j = \nabla f(y_j) = D^{-1}d\), which yields \((y_j - y^*) = H^{-1}D^{-1}d\) or \((y_j - y^*) = d' D^{-1} H^{-1}\). Substituting Equations (1) and (3) into (2) yields

\(e(y_{j+1}) = e(y_j) \left[ 1 - \frac{(d' D^{-1} d)^2}{(d' H d)(d' D^{-1} H^{-1} D^{-1} d)} \right].\) (4)

By assumption, the matrix \(D\) is symmetric and positive definite. Therefore, there exist an orthonormal matrix \(Q\) and a diagonal positive definite matrix (with the square-root of the eigenvalues of \(D\) along the diagonal) such that \(D = Q P Q'\). In order to express Equation (4) in a more convenient form, let \(r \equiv P^{-1} Q' d\) and let \(G \equiv P Q' H Q P\). Then, since \(Q Q' = I\), we get

\(d' D^{-1} d = d' Q P^{-1} P^{-1} Q' d = r' r,\)
\(d' H D = d' Q P^{-1} P Q' H Q P P^{-1} Q' d = r' P Q' H Q P r = r' G r,\)
\(d' D^{-1} H^{-1} D^{-1} d = r' P^{-1} Q' H^{-1} Q P^{-1} r = r' G^{-1} r,\)

and

which allows us to rewrite Equation (4) as

\(e(y_{j+1}) = e(y_j) \left[ 1 - \frac{(r' r)^2}{(r' G r)(r' G^{-1} r)} \right].\)

The matrix \(G\) is readily verified to be positive definite, and so the Kantorovich inequality (see Exercise 8.21 and Equation (8.18)) can be applied to obtain an upper bound on the convergence rate as

\(e(y_{j+1}) \le \frac{(\beta - 1)^2}{(\beta + 1)^2} e(y_j),\)

where \(\beta\) is the ratio of the largest to the smallest eigenvalue of the matrix \(G\).

It remains to show that the matrices \(G\) and \(DH\) have the same eigenvalues. For this purpose note that if \(\lambda\) is an eigenvalue of \(DH\) and \(x\) is a corresponding eigenvector, then \(DHx = \lambda x\), i.e., \(Q P Q' H x = \lambda x\), which yields \(P Q' H Q P z = \lambda z\), where \(z \equiv P^{-1} Q' x\). This demonstrates that