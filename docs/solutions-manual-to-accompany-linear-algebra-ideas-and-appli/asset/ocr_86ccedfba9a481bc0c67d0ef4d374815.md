Then \(\mathcal{W}'\) is a subspace of \(\mathcal{W}\) that does not contain \(Q_1\). Hence, the dimension of \(\mathcal{W}'\) is less than \(m\). We will show that \(\mathcal{W}'\) is \(A\)-invariant. Granted this, it follows from the induction hypothesis that there is an orthonormal basis \(\{Q_2, Q_3, \dots, Q_k\}\) of \(\mathcal{W}'\) consisting of eigenvectors for \(A\).

We claim that \(\mathcal{B} = \{Q_1, Q_2, Q_3, \dots, Q_k\}\) is an orthonormal basis for \(\mathcal{W}\). Since orthogonal sets are linearly independent, it suffices to show that \(\mathcal{B}\) spans \(\mathcal{W}\). To show the spanning, let \(X \in \mathcal{W}\). From formula (6.15) on page 319, the vector

```
\(\text{Orth}_{Q_1}(X) = X - c_1 Q_1\)
```

where \(c_1 = X \cdot Q_1\) is both orthogonal to \(Q_1\) and an element of \(\mathcal{W}\) (since both \(X\) and \(Q_1\) belong to \(\mathcal{W}\)) and, hence, an element of \(\mathcal{W}'\). Thus, there are scalars \(c_2, \dots, c_k\) such that

```
\(X - c_1 Q_1 = c_2 Q_2 + \cdots + c_k Q_k\)
```

proving that \(\mathcal{B}\) spans \(\mathcal{W}\). The spectral theorem now follows by mathematical induction since \(\mathcal{B}\) is clearly a basis for \(\mathcal{W}\) of the desired form.

To prove the \(A\)-invariance of \(\mathcal{W}'\), let \(W \in \mathcal{W}'\). Then, from formula (6.77) on page 384,

```
\(AW \cdot Q_1 = W \cdot A Q_1\)
\(= W \cdot \lambda_1 Q_1\)
\(= \lambda_1 (W \cdot Q_1) = 0\)
```

proving that \(AW \in \mathcal{W}'\). The spectral theorem follows.

# **True-False Questions: Justify your answers.**

+   6.24 The matrix \(A\) is symmetric and has the characteristic polynomial \(p(\lambda) = \lambda^2(\lambda - 1)^2(\lambda + 3)\). Then the nullspace of \(A\) might have dimension 2.

+   6.25 It is possible for a symmetric matrix \(A\) to have \(2 + 4i\) as an eigenvalue.

+   6.26 The polynomial \(p(\lambda) = (\lambda - 1)(\lambda - 2)^3(\lambda^2 + 1)\) could be the characteristic polynomial of a symmetric matrix.

+   6.27 It is impossible for a symmetric \(3 \times 3\) matrix \(A\) to have the vectors \([1, 2, 3]^t\) and \([1, 1, 1]^t\) as eigenvectors corresponding to the eigenvalues \(3\) and \(5\), respectively.

+   6.28 It is impossible for a symmetric \(3 \times 3\) matrix \(A\) to have the vectors \([1, 2, 3]^t\) and \([1, 1, 1]^t\) as eigenvectors corresponding to the eigenvalue \(3\).

+   6.29 Given that the matrix \(A\) below has \(-5\) and \(-10\) as eigenvalues, it follows that the quadratic curve described by \(-9x^2 + 4xy - 6y^2 = 1\) is an ellipse.

```
\(A = \begin{bmatrix} -9 & 2 \\ 2 & -6 \end{bmatrix}\)
```