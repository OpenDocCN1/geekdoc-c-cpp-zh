
From the definition of \( U \), its column space is orthogonal to the 0-eigenspace of \( A'A \) which is the nullspace of \( A \). Hence, \( X = A'B \) is orthogonal to the nullspace of \( A \), making \( X \) the least-squares solution to \( AX = B \). The matrix \( A' \) is referred to as the pseudoinverse of \( A \).

## EXAMPLE 6.23

Find the least-squares solution to the equation \( AX = B \), where \( A \) is as in Example 6.21 and \( B = [1, 2]^T \).

Solution. From the above discussion and the computations in Example 6.21,

```
X = UD^{-1}V'B
= \frac{1}{\sqrt{2}\sqrt{6}} \begin{bmatrix} \sqrt{3} & \sqrt{2} \\ 0 & \sqrt{2} \\ \sqrt{3} & -\sqrt{2} \end{bmatrix} \begin{bmatrix} 1/4 & 0 \\ 0 & 1/\sqrt{6} \end{bmatrix} \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \end{bmatrix} = \frac{1}{24} \begin{bmatrix} 13 \\ 4 \\ 5 \end{bmatrix}
```

## True-False Questions: Justify your answers.

- **6.35** It is possible for a partially orthogonal matrix to have linearly dependent columns.
- **6.36** If a partially orthogonal matrix \( A \) has linearly independent rows, then \( A \) is orthogonal.
- **6.37** If \( A \) and \( A' \) are both partially orthogonal, then \( A \) is orthogonal.
- **6.38** Given an \( m \times n \) rank \( r \) matrix \( A \), the matrix \( V \) from the RSVD (Theorem 6.27 on page 397) is uniquely determined by the choice of the matrices \( D \) and \( U \).
- **6.39** Suppose that \( A \) is a rank 10 matrix with size \( 13 \times 20 \). Let \( A = VDU' \) be a RSVD for \( A \). Then \( D \) has size \( 13 \times 13 \).
- **6.40** Suppose that \( A \) is a rank 10 matrix with size \( 13 \times 20 \). Let \( A = VDU' \) be a RSVD for \( A \). Then \( V \) has size \( 13 \times 10 \).
- **6.41** Suppose that \( A \) is a rank 10 matrix with size \( 13 \times 20 \). Let \( A = VDU' \) be a RSVD for \( A \). Then \( U \) has size \( 10 \times 20 \).
- **6.42** Suppose that \( A \) is a \( 3 \times 3 \) matrix, where \( A'A \) has eigenvalues 1, 2, and 0. Then there is only one \( 3 \times 2 \) partially orthogonal matrix \( U \) and only one \( 2 \times 2 \) partially orthogonal matrix \( V \) such that \( A = VDU' \), where
  \[
  D = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}
  \]
  [Hint: How are the columns of \( Q \) chosen?]
- **6.43** Suppose that \( A \) is a \( 3 \times 4 \) matrix where \( A'A \) has eigenvalues 1, 2 and 0. Assume that the 0 eigenspace has multiplicity 2. Then there is an infinite number of \( 4 \times 2 \) partially orthogonal matrices \( U \) and \( 2 \times 2 \) partially orthogonal matrices \( V \) such that \( A = VDU^T \), where
  \[
  D = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}
  \]
  [Hint: How are the columns of \( Q \) chosen?]

## EXERCISES

- **6.126** In parts (a)-(d), find the matrices \( U \) and \( E \) from the reduced spectral decomposition [formula (6.87) on page 396] for the given symmetric matrices.
  - **(a) ✔✔**
    \[
    A = \begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix}
    \]
  - **(b)**
    \[
    A = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}
    \]
  - **(c) ✔✔**
    \[
    B = \begin{bmatrix} 4 & 2 & 6 & -2 \\ 2 & 1 & 3 & -1 \\ 6 & 3 & 9 & -3 \\ -2 & -1 & -3 & 1 \end{bmatrix}
    \]
    [Hint: \( B = A + 2I \), where \( A \) is as in Example 6.20 on page 387.]
  - **(d)**
    \[
    B = \begin{bmatrix} -11 & 2 & 6 & -2 \\ 2 & -14 & 3 & -1 \\ 6 & 3 & -6 & -3 \\ -2 & -1 & -3 & -14 \end{bmatrix}
    \]
    [Hint: \( B = A - 13I \), where \( A \) is as in Example 6.20 on page 387.]

- **6.127** For the following matrices \( A \), find (i) the matrices \( D \) and \( U \) from Theorem 6.27 on page 397 and (ii) the matrices \( Q \) and \( E \) from Theorem 6.28 on page 401. If appropriate software is available, also find the matrix \( V = AUD^{-1} \) and \( A^+ \) [formula (6.95) on page 402]. As an aid, in some cases we have provided the eigenvalues for \( A^+ \).
  - **(a) ✔✔** \( A = \begin{bmatrix} 1 & 3 \\ -1 & 1 \\ 3 & 1 \end{bmatrix} \)
  - **(b)** \( A = \frac{1}{\sqrt{3}} \begin{bmatrix} -6 & 9 & 6 \\ -8 & -2 & -2 \end{bmatrix} \), \( 60, 15, 0 \)
  - **(c) ✔✔** \( A = \frac{1}{\sqrt{5}} \begin{bmatrix} -6 & -8 \\ 9 & 2 \\ 6 & -2 \end{bmatrix} \)
  - **(d)** \( A = \frac{1}{15} \begin{bmatrix} 19 & 8 \\ 14 & -2 \\ 10 & 20 \end{bmatrix} \)
  - **(e) ✔✔** \( A = \frac{1}{15} \begin{bmatrix} 19 & 14 & 10 \\ 8 & -2 & 20 \end{bmatrix} \), \( 0, 1, 4 \)

- **6.128** \( A \) is a \( 5 \times 3 \) matrix and \( B = A'A \) has eigenvalues and eigenvectors as indicated below. Find the matrices \( D \) and \( U \) from Theorem 6.27 on page 397.
  \[
  \lambda = 0, \begin{bmatrix} 6 \\ -2 \\ -3 \end{bmatrix} \quad \lambda = 2, \begin{bmatrix} 2 \\ -3 \\ 6 \end{bmatrix} \quad \begin{bmatrix} 3 \\ 6 \\ 2 \end{bmatrix}
  \]

- **6.129** For the matrix \( A \) described in Exercise 6.128, express the "pseudo inverse" \( A^+ \) of \( A \) in terms of \( V, D, \) and \( U \). For \( Y \) in \( \mathbb{R}^2 \), let \( X = A^+Y \). What is the "geometric" significance of \( AX \)? What is special about \( X \)?

- **6.130** In each part below you are given matrices \( V, D, \) and \( U \) and a vector \( B \). In each case, (i) verify that \( V \) and \( U \) are partially orthogonal and (ii) find the least-squares solution \( X \) of smallest magnitude to the (possibly inconsistent) system \( AX = B \), where \( A = VDU^T \). (Note: It is not necessary to compute \( A \).) [Hint: In a hand computation, rather than first computing \( A^+ \), it is easier to compute \( U(D^{-1})^t(V^tB) \).]
  - **(a)** \( \checkmark B = [2, 3]^t \)
    \[
    V = \frac{1}{13} \begin{bmatrix} 5 & -12 \\ -12 & -5 \end{bmatrix}, \quad D = \begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}, \quad U = \frac{1}{3} \begin{bmatrix} 2 & -2 \\ -2 & -1 \\ -1 & -2 \end{bmatrix}
    \]
  - **(b)** \( B = [1, -2, 1]^t \)
    \[
    V = \frac{1}{17} \begin{bmatrix} -1 & -12 \\ -12 & 9 \\ 12 & 8 \end{bmatrix}, \quad D = \begin{bmatrix} 1 & 0 \\ 0 & -2 \end{bmatrix}, \quad U = \frac{1}{17} \begin{bmatrix} -15 & -8 \\ -8 & 15 \end{bmatrix}
    \]
  - **(c)** \( \checkmark B = [1, 1, 2]^t \)
    \[
    V = \frac{1}{3} \begin{bmatrix} 2 & -2 \\ -2 & -1 \\ -1 & -2 \end{bmatrix}, \quad D = \begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}, \quad U = \frac{1}{13} \begin{bmatrix} 5 & -12 \\ -12 & -5 \end{bmatrix}
    \]
  - **(d)** \( B = [3, -2]^t \)
    \[
    V = \frac{1}{17} \begin{bmatrix} -15 & -8 \\ -8 & 15 \end{bmatrix}, \quad D = \begin{bmatrix} 1 & 0 \\ 0 & -2 \end{bmatrix}, \quad U = \frac{1}{17} \begin{bmatrix} -1 & -12 \\ -12 & 9 \\ 12 & 8 \end{bmatrix}
    \]

- **6.131** Prove that an \( m \times n \) matrix \( A \) is partially orthogonal if and only if, for all \( X \in \mathbb{R}^n \), \( |AX| = |X| \). [Hint: See the proof of Theorem 6.19 on page 359 and the remark following Proposition 6.3 on page 358.]

Prove that an \( m \times n \) matrix \( A \) is partially orthogonal if and only if for all vectors \( X \) and \( Y \) in \( \mathbb{R}^n \), \( X \cdot Y = (AX) \cdot (AY) \). What does this tell you about the angle between \( AX \) and \( AY \)? [Hint: The result of Exercise 6.131 above might help in one part.]

Suppose that \( U \) and \( V \) are partially orthogonal matrices for which the product \( UV \) is defined. Use Proposition 6.9 on page 397 to prove that \( UV \) is also partially orthogonal.

Suppose that \( U \) and \( V \) are partially orthogonal matrices for which the product \( UV \) is defined. Use the result of Exercise 6.131 to prove that \( UV \) is also partially orthogonal.

Let \( A \) be an \( m \times n \) matrix and \( B = Q'AP \) where \( Q \) is an \( m \times m \) orthogonal matrix and \( P \) is an \( n \times n \) orthogonal matrix. Suppose that a RSVD for \( B \) is \( B = VDU^T \). Show that then \( A = (QV)D(PU)' \) is a RSVD for \( A \).

## Computing the SVD Using Householder Matrices

In this exercise, we demonstrate the use of the Householder matrices from Section 6.4 in the computation of the RSVD.

In Exercise 6.85.c on page 366, it was shown that if \( X \) and \( Y \) are elements of \( \mathbb{R}^n \) with \( |X| = |Y| \), then \( M_P X = Y \), where \( P = X - Y \) and \( M_P \) is the Householder matrix (6.62) on page 362. Recall that \( M_P \) is both orthogonal and symmetric.

Let \( A' = \sqrt{3} A \) where \( A \) is the matrix from Exercise 6.127.b on page 404.

- **(a)** Note that the first column of \( A' \) is \( [-6, -8]' \). Find a \( P \in \mathbb{R}^2 \) such that \( M_P [-6, -8]' = [10, 0]' \).
- **(b)** Compute \( B = M_P A' \), where \( M_P \) is as in part (a). You should find
  \[
  M_P A' = \begin{bmatrix} 10 & -7 & -2 \\ 0 & -6 & -6 \end{bmatrix}
  \]
- **(c)** From part (b) the first row of \( M_P A' \) is \( [10, X] \), where \( X = [-7, -2] \). Then \( |X| = \sqrt{53} \approx 7.28 \). Let \( Y = [7.28, 0] \) and let \( R = X - Y \). Check that, to three-decimal accuracy, \( M_R [-7, -2]' = [7.28, 0]' \). How does it follow that, to three-decimal accuracy, \( [-7, -2] M_R = [7.28, 0]' \)?
- **(d)** Let \( Q \) be the \( 3 \times 3 \) matrix defined by \( Q = \begin{bmatrix} 1 & 0 \\ 0 & M_R \end{bmatrix} \) where \( M_R \) is as in part (c). Let \( M_P \) be as in part (a). Compute \( C = M_P A' Q' \). You should get a matrix of the form
  \[
  C = \begin{bmatrix} a & b & 0 \\ 0 & c & d \end{bmatrix}
  \]
