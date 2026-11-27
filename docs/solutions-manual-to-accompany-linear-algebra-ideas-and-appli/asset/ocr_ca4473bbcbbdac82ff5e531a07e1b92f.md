# The Cayley-Hamilton Theorem

+   7.21 Suppose that the characteristic polynomial of A is \( P_A(\lambda) = \lambda^3(\lambda - 1)^5 \).
+   
+   (a) Prove that \( A(A - I) = (A - I)A \).
+   (b) Prove that \( A^3(A - I)^5 X = \mathbf{0} \) for all \( X \in \mathbb{K}^8(A, 0) \).
+   (c) Prove that \( A^3(A - I)^5 X = \mathbf{0} \) for all \( X \in \mathbb{K}^8(A, 1) \).
+   (d) Prove that \( A^3(A - I)^5 = \mathbf{0} \).

7.22 Suppose that A is an \( n \times n \) matrix And \( P_A(\lambda) = \pm(\lambda - \lambda_1)^{y_1}(\lambda - \lambda_2)^{y_2} ... (\lambda - \lambda_k)^{y_k} \). Prove that

\(\pm(A - \lambda_1 I)^{y_1}(A - \lambda_2 I)^{y_2} ... (A - \lambda_k I)^{y_k} = \mathbf{0}\)

Remark. The result just proved is the Cayley-Hamilton theorem, which states that \( P_A(A) = \mathbf{0} \).

# CHAPTER SUMMARY

In this chapter we completed, and extended, the discussions of eigenvectors and diagonalization begun in Chapter 5. Let A be an \( n \times n \) matrix and \( \lambda \in \mathbb{K} \) where \( \mathbb{K} \) can be either \( \mathbb{R} \) or \( \mathbb{C} \). A \( \lambda \)-eigenvector X for A is an element of \( \mathbb{K}^n \) such that \( (A - \lambda I)X = \mathbf{0} \); X is a \( \lambda \) generalized eigenvector if there is an n such that \( (A - \lambda I)^n X = \mathbf{0} \). For A generalized eigenvectors to exist, \( \lambda \) must be an eigenvalue of A.

The main result of this chapter is Theorem 7.1 on page 431 which asserts, among other things, that if all of the eigenvalues of A belong to \( \mathbb{K} \), then there is a basis of \( \mathbb{K}^n \) with each basis element being a generalized eigenvector for A. One important consequence is that we can use such a basis to compute \( A^k \). This computation is particularly simple if we use a *chain basis*. [See formula (7.9) on page 423 and the supporting work.]

In the diagonalizable case, there exists \( n \times n \) matrices Q and J,Q invertible and J diagonal, such that \( A = QJQ^{-1} \). In the general case, according to Theorem 7.2 on page 440, the same is true except that now J is upper triangular, bidiagonal, with the second diagonal entries equal to 0 or 1. In either case, the diagonal entries of D are the eigenvalues of A. The matrix Q is just the matrix whose columns are the elements of some chain basis for A. The matrix J is the **Jordan canonical form** for A.