So far, so good. When we attempt to express \( B \) as a linear combination of the eigenvectors, however, we run into difficulty. Clearly, there are no scalars \( a \) and \( b \) such that

\([1, 1, 1]^t = a[1, 0, 0]^t + b[3, 2, 4]^t\)

Thus, the technique breaks down: we cannot compute \( A^{100} B \) in this manner.

The difference between Examples 5.3 and 5.4 is a matter of dimension. In Example 5.3, we found a set containing three linearly independent eigenvectors. This set then formed a basis for \( \mathbb{R}^3 \), allowing us to express any given vector \( B \) in \( \mathbb{R}^3 \) as a linear combination of eigenvectors. In Example 5.4, we found only two linearly independent eigenvectors, which were not sufficient to span \( \mathbb{R}^3 \). We use the terms “diagonalizable” and “deficient” to distinguish between these two types of behavior.

**Definition 5.2.** An \( n \times n \) matrix \( A \) is **diagonalizable** over \( \mathbb{R} \) if there is a basis for \( \mathbb{R}^n \) consisting of eigenvectors for \( A \). Such a basis is called an **eigenbasis**. Otherwise, \( A \) is said to be **deficient** (over \( \mathbb{R} \)).

Notice that in Example 5.3 the characteristic polynomial factors as \(-(\lambda - 1)^2(\lambda - 3)\). In general, the **multiplicity** of an eigenvalue \( \lambda_i \) of an \( n \times n \) matrix \( A \) is the number of times \( \lambda - \lambda_i \) is a factor of the characteristic polynomial \( p(\lambda) \) of \( A \). Thus, in Example 5.3, \( \lambda = 1 \) is an eigenvalue of multiplicity 2 and \( \lambda = 3 \) is an eigenvalue of multiplicity 1. The dimensions of the corresponding eigenspaces were 2 and 1 as well. Theorem 5.2 below implies that the dimension of the eigenspace of an \( n \times n \) matrix \( A \) is at most equal to the multiplicity of the corresponding eigenvalue.

In Example 5.4, the polynomial factors as \(-(\lambda - 3)^2(\lambda - 5)\). As the preceding comments indicate, the root \( \lambda = 5 \) can produce only one linearly independent eigenvector. To get three linearly independent eigenvectors, we would need to get two from the \( \lambda = 3 \) root. Thus, the deficiency of this matrix is attributable to the fact that \( \lambda = 3 \) is an eigenvalue of multiplicity 2, which produces only one linearly independent eigenvector. In general, an \( n \times n \) matrix is deficient if any one of its eigenvalues produces fewer than \( m \) linearly independent eigenvectors, where \( m \) is the multiplicity of the eigenvalue. The following theorem, which follows from Theorem 7.1 on page 431, summarizes these comments.

**Theorem 5.2.** Let \( p(\lambda) \) be the characteristic polynomial for an \( n \times n \) matrix \( A \) and let \( \lambda_1, \lambda_2, \dots, \lambda_k \) be the roots of \( p(\lambda) \). Then the dimension \( d_i \) of the \( \lambda_i \)-eigenspace of \( A \) is at most the multiplicity \( m_i \) of \( \lambda_i \) as a root of \( p(\lambda) \). Thus, \( A \) is deficient if \( d_i < m_i \) for any \( i \).

The techniques described in this section also require modification if the characteristic polynomial does not have roots. Consider, for example, the matrix

\( A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix} \)