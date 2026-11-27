Then (as the reader may check)

\( \det(A - \lambda I) = \lambda^2 + 1 \)

There are no real roots to \(\lambda^2 + 1 = 0\)—hence, no eigenvectors—at least if we use only real numbers.

This is not a serious problem. Its solution, however, requires using complex matrices. This explains the expression “over \(\mathbb{R}\)” in Definition 5.2: matrices diagonalizable using complex numbers are said to be “diagonalizable over \(\mathbb{C}\).” The matrix \(A\) in the preceding paragraph is not diagonalizable over \(\mathbb{R}\) but is diagonalizable over \(\mathbb{C}\). Diagonalization over \(\mathbb{C}\) is discussed in Section 5.5.

# True-False Questions: Justify your answers.

+   5.1 If \(A\) is an \(n \times n\) matrix that has zero for an eigenvalue, then \(A\) cannot be invertible.
+   5.2 There is no \(3 \times 3\) matrix \(A\) with \(p_A(\lambda) = (\lambda - 2)^2(\lambda - 3)\).
+   5.3 If \(A\) is a \(3 \times 3\) matrix with \(p_A(\lambda) = (2 - \lambda)^3\) then:
+   (a) There is a nonzero vector X such that \(AX = 2X\).
+   (b) Then there is at most one nonzero vector X such that \(AX = 3X\).
+   (c) There are two linearly independent vectors \(X_1\) and \(X_2\) such that \(AX_i = 2X_i\).
+   5.4 The sum of two eigenvectors is an eigenvector.
+   5.5 If \(X\) is an eigenvector for \(A\) with eigenvalue 3, then \(2X\) is an eigenvector for \(A\) with eigenvalue 6.
+   5.6 If \(X\) is an eigenvector for an \(n \times n\) matrix \(A\), then \(X\) is also an eigenvector for \(2A\).
+   5.7 If 3 is an eigenvalue for \(A\), then 9 is an eigenvalue for \(A^2\).
+   5.8 Suppose that \(A\) is a \(3 \times 3\) matrix with 2 and 3 as its only eigenvalues. Then \(A\) is deficient.
+   5.9 The only nondeficient \(3 \times 3\) matrix that has 1 as its only eigenvalue is the identity matrix. [Hint: What is the dimension of the \(\lambda = 1\) eigenspace in this context.]
+   5.10 Suppose that \(p_A(\lambda) = -\lambda^2(\lambda - 2)(\lambda + 3)^2\). Then, the nullspace of \(A\) is at most two-dimensional.
+   5.11 There is a \(3 \times 3\) matrix with eigenvalues 1, 2, 3, and 4.

# EXERCISES

+   5.1 ✓For the following matrices \(A\), determine which of the given vectors are eigenvectors and which are not. For those that are, give the eigenvalue.



+   (a) \(\begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}\) , \(X = \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}\) , \(Y = \begin{bmatrix} 1 \\ 1 \\ 2 \end{bmatrix}\)