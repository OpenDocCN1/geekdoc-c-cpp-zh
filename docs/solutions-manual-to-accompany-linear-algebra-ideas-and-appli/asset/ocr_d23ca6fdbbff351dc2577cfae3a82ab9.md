Remark. The spanning vectors just computed are linearly independent since each has a 1 in a position where the other has a 0 (Proposition 1.1 on page 9). Specifically, the first has a 1 in the third position while the second is 0 in this position, and the second has a 1 in the fourth position while the first is 0 in this position. The reason for this is not difficult to understand. From formula (1.49), the first spanning vector is the solution obtained by setting \(x_3 = 1\) and \(x_4 = 0\). Hence, it must have a 1 in the third position and a 0 in the fourth position. Similarly, the second spanning vector is obtained by setting \(x_3 = 0\) and \(x_4 = 1\) and thus must have a 0 in the third position and a 1 in the fourth position. The following theorem asserts that the same is true for any system.

# Theorem 1.12

Let \(A\) be an \(m \times n\) matrix. The spanning vectors for the solution set of the system \(AX = 0\) span the nullspace of \(A\) and are linearly independent.

# Proof.

In the augmented matrix for the system \(AX = 0\), all the entries in the last column are 0. Hence, the translation vector is 0. Thus, from formula (1.27) on page 51, the general solution to the system is expressible as

```
\(X = x_{i_1}X_1 + x_{i_2}X_2 + \dots + x_{i_k}X_k\)
```

where \(x_{i_j}\) is the \(j\)th nonpivot variable and \(X_j\) the corresponding spanning vector. It follows that the spanning vectors span the nullspace of \(A\).

From this equation, \(X_j\) is the solution obtained by setting \(x_{i_j} = 1\) and all the other nonpivot variables to 0. In particular, the vector \(X_j\) has a 1 in the \(j\)th position while the others have a zero in this position. The linear independence now follows from Proposition 1.1 on page 9.

We finish this section with an important comment concerning subspaces of vector spaces. The property of being a subspace can be broken down into three statements called the **subspace properties**. We leave the proof of the following theorem as an exercise (Exercise 1.113).

# Theorem 1.13 (Subspace Properties).

A subset \(\mathcal{W}\) of a vector space is a subspace if and only if all of the following properties hold:

+   1. If \(X\) and \(Y\) belong to \(\mathcal{W}\), then \(X + Y\) is in \(\mathcal{W}\).
+   2. For all \(X\) in \(\mathcal{W}\) and all scalars \(a\), the element \(aX\) belongs to \(\mathcal{W}\).
+   3. \(0 \in \mathcal{W}\).

# EXAMPLE 1.18

Which of the following sets of functions is a subspace of the space \(\mathcal{F}(\mathbb{R})\) of all real-valued functions on \(\mathbb{R}\)? Which of the subspace properties fail for the set which is not a subspace of \(\mathcal{F}(\mathbb{R})\)?

```
\(\mathcal{V} = \{f \mid f(2) = 0\}\)
\(\mathcal{W} = \{f \mid f(2) = 3\}\)
```