where I is the n x n identity matrix and 0 is the m x n zero matrix. However, it follows from equation (6.88) that

```
B(U^T U - I) = 0
```

Equality (6.92) follows since A and B have the same nullspace from the proof of Proposition 6.6 on page 375, finishing our proof.

The decomposition (6.89) is referred to as the **reduced singular value decomposition (RSVD)** of A and diagonal entries of D are the **singular values** of A. They yield important information concerning the matrix. For example, we have noted previously that round-off errors can cause the rank of a matrix A to differ from the number of nonzero rows of a computed echelon form of A. Hence, finding the rank A by counting the nonzero rows in a computed echelon form of A might yield erroneous results.

Since the number of nonzero singular values equals the rank, we can use the singular values to find the rank. Of course, round-off errors can also change the number of nonzero singular values. However, hopefully, any spurious singular values would be very small in magnitude. Hence, we could use the number of singular values greater than some prescribed tolerance ε as the definition of what might be referred to as the "numerical" rank of A.

We can find the RSVD for an m x n matrix A by repeating the steps in the proof of Theorem 6.27. Explicitly, the steps are:

+   1. Find an ordered orthonormal eigenbasis \(\{Q_1, Q_2, \dots, Q_n\}\) for \(B = A^T A\), where the \(Q_i\) correspond to the eigenvalue \(\lambda_i\) of B and where the \(Q_i\) are ordered so that \(\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n\). We let \(U = [Q_1, Q_2, \dots, Q_n]\), where \(\{\lambda_1, \lambda_2, \dots, \lambda_r\}\) is the set of nonzero \(\lambda_i\).
+   
+   2. Let D be the r x r diagonal matrix whose main diagonal entries are \(d_{ii} = \sqrt{\lambda_i}\), \(1 \le i \le r\), and let \(V = A U D^{-1}\).

# EXAMPLE 6.21

Find the RSVD for the following matrix:

```
A = \begin{bmatrix} 1 & -1 & 3 \\ 3 & 1 & 1 \end{bmatrix}
```

Solution. We compute

```
A^T A = \begin{bmatrix} 10 & 2 & 6 \\ 2 & 2 & -2 \\ 6 & -2 & 10 \end{bmatrix}
```

The characteristic polynomial is

```
p(\lambda) = \lambda^3 - 22\lambda^2 + 96\lambda
```