For n = 1, by Theorem 5.9.b, A has a real eigenvalue with corresponding real eigenvector v. This single vector serves as the required 1 orthogonal real eigenvector.

Now assume the statement of the theorem is true for vector spaces of dimension less than n > 1. Once again, by Theorem 5.9.b, A has a real eigenvalue \lambda with corresponding real eigenvectors v_1, ..., v_k forming a basis for the eigenspace E_\lambda. Apply the Gram-Schmidt process to v_1, ..., v_k to obtain an orthogonal basis for E_\lambda, say v_1, ..., v_k. If k = n, then we are done, otherwise set U = E_\lambda^\perp and by Theorem 5.7, write V = U \oplus U^\perp.

We claim that if w \in U^\perp, then Aw \in U^\perp. To verify this it's enough to show that Aw \cdot v_i = 0 for i = 1, ..., k. Indeed,

Aw \cdot v_i = (Aw)^T v_i = w^T A^T v_i = w^T Av_i = w^T \lambda v_i = \lambda(w^T v_i) = \lambda(w \cdot v_i) = 0.

Therefore T_\lambda is a linear operator on U^\perp. Now dim U^\perp < n, so by induction T_\lambda and therefore A has orthogonal real eigenvectors with real eigenvalues, say v_{k+1}, ..., v_n. Now since v_{k+1}, ..., v_n \in U^\perp this implies that v_1, v_2, ..., v_n are orthogonal.

In lieu of Theorem 5.11 we have the following Corollary:

# **Corollary 5.3** A real symmetric matrix is similar to a real diagonal matrix via an orthogonal matrix. In other words, if A is real symmetric, then there exists a diagonal matrix D and a matrix P such that P^T P = I such that P^T A P = D.

# **Proof 5.19** Let A be a real symmetric n x n matrix. By Theorem 5.11 there exist real eigenvectors for A with respect to real eigenvalues which form an orthogonal basis for R^n. Normalize these vectors and let them be the columns of an orthogonal matrix P. The rest of the proof relies on the fact that matrix representations of a linear operator are similar.

# **Example 5.29** In this example we illustrate Corollary 5.3. Consider the 3 x 3 symmetric matrix

| 1 | 1 | 3 |
| 1 | 3 | 1 |
| 3 | 1 | 1 |

One can compute the eigenvalues of A to be -2, 2 and 5 with corresponding eigenvectors (normalized) as [-1/\sqrt{2}, 0, 1/\sqrt{2}], [1/\sqrt{6}, -2/\sqrt{6}, 1/\sqrt{6}] and [1/\sqrt{3}, 1/\sqrt{3}, 1/\sqrt{3}]. Drop these vectors in columns to form the orthogonal matrix

| -1/\sqrt{2} | 1/\sqrt{6} | 1/\sqrt{3} |
| 0 | -2/\sqrt{6} | 1/\sqrt{3} |
| 1/\sqrt{2} | 1/\sqrt{6} | 1/\sqrt{3} |

The reader can check that P^T P = I and that P^T A P produces a diagonal matrix with the eigenvalues -2, 2 and 5 on the diagonal.