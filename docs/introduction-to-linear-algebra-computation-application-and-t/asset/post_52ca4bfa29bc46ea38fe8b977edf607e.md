
- d. Find a basis \( B \) for \( P_2 \) which makes \( [T]_B \) diagonal and exhibit the matrix \( [T]_B \).

- 7. Consider the following matrix:

  \( A = \begin{bmatrix} -3 & -2 \\ 2 & 2 \end{bmatrix} \).

  - a. Find an invertible matrix \( P \) such that \( P^{-1}AP \) is diagonal.
  - b. Use part a. to compute \( A^5 \).

- 8. Repeat the previous exercise with the following matrix:

  \( A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} \).

- 9. Repeat the previous exercise with the following matrix:

  \( A = \begin{bmatrix} -7 & 0 & 5 \\ 0 & 3 & 0 \\ -10 & 0 & 8 \end{bmatrix} \).

- 10. Consider the matrix \( A = \begin{bmatrix} 1 & 2 \\ 3 & 2 \end{bmatrix} \).

  - a. Find a matrix \( P \) which makes \( A \) similar to a diagonal matrix.
  - b. Use part a to compute \( A^3 \).
  - c. When would a \( 2 \times 2 \) matrix **not** be similar to a diagonal matrix by this method?

- 11. Prove if \( A \) is a 2 by 2 symmetric matrix, then \( A \) is diagonalizable.

- 12. Prove if \( A \) is a 2 by 2 matrix, then the sum of the entries on the diagonal of \( A \) equals the sum of the eigenvalues of \( A \) and \( |A| \) equals the product of the eigenvalues of \( A \).

- 13. Prove that the following statement can be added to the list of equivalent statements in Theorem 3.7:

  x. \( \lambda = 0 \) is not an eigenvalue of \( A \).

- 14. Prove that \( A \in M_{nn} \) and \( A^T \) have the same eigenvalues.

- 15. Prove that similar matrices have the same eigenvalues.

- 16. Prove for \( A, B \in M_n \) that \( AB \) and \( BA \) have the same eigenvalues.

- 17. Prove that if \( X_1, \dots, X_m \) are sets each consisting of linearly independent vectors such that the following sum is a direct sum (see Section 3.1, Exercise 17):

  \( \text{span}(X_1) + \text{span}(X_2) + \cdots + \text{span}(X_m) \),

  then \( X_1 \cup \cdots \cup X_m \) is linearly independent.

- 18. Given a matrix \( A \in M_{mn} \), consider the linear transformation \( T \in L(\mathbb{R}^n) \) by \( T(v) = Av \). Prove that \( [T]_{ST} = A \).

- 19. Prove that for \( A, P \in M_{nn} \) and \( P \) invertible, we have \( (PAP^{-1})^n = PA^n P^{-1} \).

- 20. Prove that if \( \lambda \in \mathbb{C} \) and \( Av = \lambda v \) for \( v \in \mathbb{C}^n \), then \( A\overline{v} = \overline{\lambda}\overline{v} \).

- 21. Consider the linear transformation defined as follows: Let \( \mathcal{C} \) represent the vector space of continuous functions and \( T : \mathcal{C} \to \mathcal{C} \) by

  \( T(f)(x) = \int_0^x f(t) \, dt \)

  Show that \( T \) has no eigenvalues.

- 22. Prove parts ii and iii of Theorem 4.9.

- 23. Prove part ii of Theorem 4.10.

- 24. Prove Corollary 4.5.

## 4.7 AXIOMATIC DETERMINANT

This section is a bit more on the theoretical side than on the application side. It can be easily skipped, but some students may find it mathematically interesting. In it we determine the axioms for which the determinant is uniquely defined. One consequence is that all our definitions of determinant in earlier sections must coincide since they all satisfy these axioms. For the definition below, recall the notation for the cartesian product of vector spaces, namely for a vector space \( V \),

\( V^n = \underbrace{V \times V \times \cdots \times V}_{\text{n times}} = \{ (v_1, v_2, \dots, v_n) : v_1, v_2, \dots, v_n \in V \}.\)

### Definition 4.14

Let \( V = \mathbb{R}^n \). A function \( d : V^n \to \mathbb{R} \) is \( n \)-linear if it is linear in each of its coordinates, i.e. for any \( 1 \le i \le n \) and any \( v_1, \dots, v_i, v'_i, \dots, v_n \in V \) we have

- 1. \( d(v_1, \dots, v_i + v'_i, \dots, v_n) = d(v_1, \dots, v_i, \dots, v_n) + d(v_1, \dots, v'_i, \dots, v_n) \) and
- 2. \( d(v_1, \dots, av_i, \dots, v_n) = ad(v_1, \dots, v_i, \dots, v_n) \) for any \( a \in \mathbb{R} \).

### Example 4.33

We list here several important examples of n-linear functions.

- 1. Any linear transformation \( T \in L(\mathbb{R}^n, \mathbb{R}) \) is a 1-linear function (these functions are sometimes called **linear functionals**).
- 2. Any inner product on \( \mathbb{R}^n \) is a 2-linear (or **bilinear**) function.
- 3. If we represent a matrix \( A = (c_1, c_2, ..., c_n) \) as an n-tuple of its columns, then the determinant is an n-linear function.

We list a couple results about n-linear functions which are left as exercises for the reader.

### Lemma 4.8

- 1. If \( (v_1, v_2, ..., v_n) \) includes a coordinate which is the zero vector, then \( d(v_1, v_2, ..., v_n) = 0 \).
- 2. Any linear combination of n-linear functions is again n-linear.
- 3. An n-linear function on \( \mathbb{R}^n \) is completely determined by its values on the inputs \( (e_{\sigma(1)}, e_{\sigma(2)}, ..., e_{\sigma(n)}) \),

  where \( e_1, e_2, ..., e_n \) is the standard basis for \( \mathbb{R}^n \) and \( \sigma \) is any permutation of the numbers \( 1, 2, ..., n \).

Our focus in this section will be n-linear functions for which the inputs are matrices represented in columns (see Example 3 above). The goal is to determine what additional properties (i.e. axioms) this type of n-linear function needs in order to completely characterize the determinant, since there are other such n-linear functions with the very same domain, but which are not the determinant function.

### Example 4.34

For \( A = [a_{ij}] \in M_{nn} \) the function defined by \( d(A) = a_{11}a_{22} \cdots a_{nn} \) has the same domain as a determinant, however it is an n-linear function different from the determinant function.

### Definition 4.15

An n-linear function d is **alternating** if \( d(v_1, v_2, ..., v_n) = 0 \) whenever some \( v_i = v_j \) (\( i \neq j \)).

### Lemma 4.9

An n-linear function d is alternating iff interchanging any two vectors in the n-tuple \( (v_1, v_2, ..., v_n) \) reverses the sign of the output of d.

### Proof 4.18

For one direction, assume first that d is alternating. Then

\[
0 = d(v_1, ..., \underbrace{v_i + v_j}_{\text{ith slot}}, ..., \underbrace{v_i + v_j}_{\text{jth slot}}, ..., v_n) =
d(v_1, ..., v_i, ..., v_i, ... v_n) + d(v_1, ..., v_i, ..., v_j, ... v_n) +
d(v_1, ..., v_j, ..., v_i, ... v_n) + d(v_1, ..., v_j, ..., v_j, ... v_n) =
d(v_1, ..., v_i, ..., v_j, ... v_n) + d(v_1, ..., v_j, ..., v_i, ... v_n).
\]

Therefore,

\[
d(v_1, ..., v_i, ..., v_j, ... v_n) = -d(v_1, ..., v_j, ..., v_i, ... v_n).
\]

For the reverse direction, consider the output

\[
d(v_1, ..., \underbrace{v_i}_{\text{ith slot}}, ..., \underbrace{v_j}_{\text{jth slot}}, ..., v_n).
\]

Interchanging the ith and jth coordinate yields the same n-tuple, however by assumption

\[
d(v_1, ..., v_i, ..., v_i, ..., v_n) = -d(v_1, ..., v_i, ..., v_i, ..., v_n)
\]

and so

\[
2d(v_1, ..., v_i, ..., v_i, ..., v_n) = 0 \quad \text{or} \quad d(v_1, ..., v_i, ..., v_i, ..., v_n) = 0.
\]

It will be useful later on in this section to prove the following additional characterization of alternating:

### Lemma 4.10

An n-linear function d is alternating iff interchanging of any two adjacent vectors in the n-tuple \( (v_1, v_2, ..., v_n) \) reverses the sign of the output of d.

### Proof 4.19

One direction is an immediate consequence of Lemma 4.9. For the other direction, assume that interchanging of any two adjacent vectors in the n-tuple \( (v_1, v_2, ..., v_n) \) changes the sign of the output of d. We shall show that interchanging any two vectors in the n-tuple \( (v_1, v_2, ..., v_n) \) changes the sign of the output of d, which by Lemma 4.9 completes the proof. Consider the two outputs

\[
d(..., \underbrace{v_i}_{\text{ith slot}}, ..., \underbrace{v_j}_{\text{jth slot}}, ...) \quad \text{and} \quad d(..., \underbrace{v_j}_{\text{ith slot}}, ..., \underbrace{v_i}_{\text{jth slot}}, ...).
\]

We can move from the first output to the second by a sequence of interchanges of adjacent vectors the number of which is \( (j - i) + (j - i) - 1 \) or \( 2(j - i) - 1 \), so that by assumption

\[
d(..., \underbrace{v_j}_{\text{ith slot}}, ..., \underbrace{v_i}_{\text{jth slot}}, ...) =
(-1)^{2(j-i)-1} d(..., \underbrace{v_i}_{\text{ith slot}}, ..., \underbrace{v_j}_{\text{jth slot}}, ...) =
- d(..., \underbrace{v_i}_{\text{ith slot}}, ..., \underbrace{v_j}_{\text{jth slot}}, ...).
\]

The following result states that there can be at most one n-linear alternating function with the additional property that it equals 1 on the n-tuple \( (e_1, e_2, ..., e_n) \). This result will lead to the uniqueness of the determinant.

### Theorem 4.11

If \( d_1 \) and \( d_2 \) are two n-linear alternating function satisfying the additional property that \( d_i(e_1, e_2, ..., e_n) = 1 \) for \( i = 1, 2 \), then \( d_1 = d_2 \).

### Proof 4.20

Set \( f = d_1 - d_2 \) which is an n-linear function, by part 1 of Lemma 4.8, and is certainly still alternating. By expressing each \( v_i \) as a linear combination of the standard basis \( e_1, e_2, ..., e_n \) one can eventually express \( f(v_1, v_2, ..., v_n) = af(e_1, e_2, ..., e_n) \) for some scalar \( a \in \mathbb{R} \). Therefore,

\[
d_1(v_1, v_2, ..., v_n) - d_2(v_1, v_2, ..., v_n) = a[d_1(e_1, e_2, ..., e_n) - d_2(e_1, e_2, ..., e_n)] = 0.
\]

Hence, \( d_1(v_1, v_2, ..., v_n) = d_2(v_1, v_2, ..., v_n) \) for all n-tuples \( (v_1, v_2, ..., v_n) \).

### Theorem 4.12

Expanding on a row or column of a matrix to compute the determinant yields an n-linear alternating function satisfying the additional property that its value on \( I_n \) equals 1.

### Proof 4.21

The proof is done by induction on n. For n = 1, since the determinant is the identity map, it is certainly 1-linear, alternating (vacuously) and its value on \( I_1 = [1] \) equals 1. For n > 1, let's first reestablish our notation for expanding on row i for \( A \in M_{nn} \):

\[
|A|_n = \sum_{j=1}^n (-1)^{i+j} a_{ij} |A_{ij}|_{n-1}.
\]

Since \( |*|_n \) is a linear combination of \( |*|_{n-1} \)'s and by induction the determinant function on the \( A_{ij} \)'s is (n - 1)-linear, it follows from part 1 of Lemma 4.8 that the determinant on A is n-linear. We now show it is alternating. By Lemma 4.10, it's enough to consider a matrix A with two adjacent equal columns, say column k and
