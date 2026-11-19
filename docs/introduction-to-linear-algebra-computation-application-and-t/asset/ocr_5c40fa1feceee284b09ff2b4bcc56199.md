**Proposition 7.1** A symmetric matrix \( A \in M_{nn} \) is positive semi-definite iff there exists a matrix \( B \in M_{mn} \) such that \( A = B^T B \).

**Proof 7.4** One direction is found in Exercise 6.b of Section 7.1. For the other direction, assume A is symmetric and positive definite. Since A is symmetric, by Corollary 5.3, there exists an orthogonal matrix P and diagonal matrix D such that \( P^T A P = D \), where the diagonal entries in D are (real) eigenvalues of A. Since A is positive semi-definite, by Theorem 7.2.b, A has only non-negative eigenvalues. Therefore, the matrix \( D^{1/2} \) is a real matrix. Set \( B = D^{1/2} P^T \). Then

\( B^T B = P D^{1/2} D^{1/2} P^T = P D P^T = A. \)

**Example 7.7** We point out that the proof of Proposition 7.1 is constructive and yields an algorithm for expressing A as \( B^T B \) which we illustrate now. Consider the positive semi-definite symmetric matrix from Example 7.5.3.

\( A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 0 \end{bmatrix} . \)

We have seen that the eigenvalues of this matrix are 0, 1, 3. The corresponding normalized eigenvectors are \( [0, 0, 1] \), \( [-1/\sqrt{2}, 1/\sqrt{2}, 0] \) and \( [1/\sqrt{2}, 1/\sqrt{2}, 0] \). Therefore, the orthogonal matrix which diagonalizes A is

\( P = \begin{bmatrix} 0 & -1/\sqrt{2} & 1/\sqrt{2} \\ 0 & 1/\sqrt{2} & 1/\sqrt{2} \\ 1 & 0 & 0 \end{bmatrix} . \)

According to Proposition 7.1, set

\( B = D^{1/2} P^T = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & \sqrt{3} \end{bmatrix} \begin{bmatrix} 0 & 0 & 0 \\ -1/\sqrt{2} & 1/\sqrt{2} & 0 \\ 1/\sqrt{2} & 1/\sqrt{2} & 0 \end{bmatrix} = \begin{bmatrix} 0 & 0 & 0 \\ -1/\sqrt{2} & 1/\sqrt{2} & 0 \\ \sqrt{3}/\sqrt{2} & \sqrt{3}/\sqrt{2} & 0 \end{bmatrix} . \)

One can check that \( B^T B \) does indeed equal A.

One final note on Proposition 7.1. The matrix B is not uniquely determined and furthermore there is a choice of B which is upper triangular. Such a decomposition always exists and is called the Cholesky decomposition.