A second property that we do not have for matrix multiplication is the cancellation property, i.e. \(AB = AC\) does not necessarily imply that \(B = C\) (exercise).

We state two facts whose proofs will be left as an exercise.

**Lemma 1.1** Let \(A \in M_{mn}\) and \(B \in M_{nr}\). If \(B = [c_1 \ c_2 \ ... \ c_r]\) (in columns), then \(AB = [Ac_1 \ Ac_2 \ ... \ Ac_r]\) (in columns).

**Lemma 1.2** Let \(A = [c_1 \cdots c_n] \in M_{mn}\) (in columns) and \(u = [a_1, ..., a_n] = \begin{bmatrix} a_1 \\ \vdots \\ a_n \end{bmatrix} \in \mathbb{R}^n\). Then \(Au = a_1c_1 + \cdots + a_nc_n\).

We are now in a position to define exponentiation for square matrices.

**Definition 1.12** Let \(A \in M_{mn}\) and \(k\) be a positive integer. We define matrix exponentiation as follows:

+   * \(A^0 = I\)
+   * \(A^1 = A\)
+   * \(A^2 = AA\)
+   * In general, for positive integer \(k\), \(A^k = \underbrace{AA \cdots A}_{k \text{ times}}\)

We state without proof (although they can be easily verified by induction) the usual properties of exponentiation:

**Theorem 1.7** For a square matrix \(A\) the following are true:

+   i. \(A^k A^l = A^{k+l}\).
+   ii. \((A^k)^l = A^{kl}\).

# EXERCISES

1. Consider the following matrices:

\(A = \begin{bmatrix} 1 & 0 & -1 \\ 2 & 3 & 1 \end{bmatrix} \quad B = \begin{bmatrix} 1 & 3 \\ 0 & -2 \end{bmatrix}.\)

+   a. If possible, compute \(AB\) and \(BA\).

+   b. Compute \(B^3\).