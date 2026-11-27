where D is the n x n matrix on the right in equation (6.29) and Q = [Q1, Q2, ..., Qn] is the m x n matrix having the Qi as columns. The matrix D is a diagonal matrix in that its only nonzero entries lie on the main diagonal. An m x n matrix, such as Q, whose columns form an orthonormal subset of R^m, is said to be partially orthogonal. We study such matrices in Section 6.7 on page 396.

Equation (6.28) may be written as

```
A = QDU
```

The matrix DU, which is easily seen to be upper triangular, is often denoted by "R." The resulting factorization A = QR is called the "QR decomposition." We summarize these comments in the following theorem:

Theorem 6.10 (QR Factorization Theorem). Let A be an m x n matrix with linearly independent columns. Then we may write A = QDU where Q is an m x n partially orthogonal matrix, D is an n x n diagonal matrix with strictly positive entries, and U is an n x n upper triangular, unipotent matrix. The matrix R = DU is an upper triangular matrix.

# EXAMPLE 6.9

Find the QDU factorization for

| 1 | 1 | 1 |
| 0 | -2 | 1 |
| 1 | 0 | 3 |

Solution. The columns of A are A1 = [1, 0, 1]', A2 = [1, -2, 0]', and A3 = [1, 1, 3]'. The Gram-Schmidt process produces

```
P_1 = A_1 = [1, 0, 1]' (6.30)
```

and

```
P_2 = A_2 - \frac{A_2 \cdot P_1}{P_1 \cdot P_1} P_1
= A_2 - \frac{1}{2} P_1
= \frac{1}{2}[1, -4, -1]' (6.31)
```

and

```
P_3 = A_3 - \frac{A_3 \cdot P_1}{P_1 \cdot P_1} P_1 - \frac{A_3 \cdot P_2}{P_2 \cdot P_2} P_2
= A_3 - 2P_1 + \frac{1}{2} P_2
= \frac{1}{3}[-5, -4, -7] (6.32)
```