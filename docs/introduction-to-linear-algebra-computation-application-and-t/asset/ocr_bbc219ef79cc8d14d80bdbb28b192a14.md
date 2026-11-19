# 2.9 DETERMINANT

The determinant is a function whose inputs are square matrices and whose outputs are scalars. We will eventually give a general definition of the determinant, but first we introduce it in some special cases.

Let us first establish our notation. For a square matrix \(A\), the determinant of \(A\) will be denoted by \(|A|\) or \(det(A)\) (keep in mind that \(|A|\) is a scalar).

+   For a \(1 \times 1\) matrix \(A = [a]\), \(|A| = a\).

**Example 2.37** If \(A = [-6]\), then \(|A| = -6\).

+   For a \(2 \times 2\) matrix \(A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}\), \(|A| = \begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc\).

**Example 2.38** \(\begin{vmatrix} 1 & -3 \\ 2 & 4 \end{vmatrix} = (1)(4) - (-3)(2) = 10\).

+   For a \(3 \times 3\) matrix \(A = \begin{bmatrix} a & b & c \\ d & e & f \\ g & h & i \end{bmatrix}\),

\(|A| = \begin{vmatrix} a & b & c \\ d & e & f \\ g & h & i \end{vmatrix} = (a) \begin{vmatrix} e & f \\ h & i \end{vmatrix} - (b) \begin{vmatrix} d & f \\ g & i \end{vmatrix} + (c) \begin{vmatrix} d & e \\ g & h \end{vmatrix}\).

Notice that the \(2 \times 2\) determinants in the definition of a \(3 \times 3\) determinant are easy to remember. For instance, the \(2 \times 2\) determinant next to \(a\) is obtained by crossing out in the \(3 \times 3\) determinant the row and column in which \(a\) appears. For \(b\) cross out the row and column in which \(b\) appears, and the same for \(c\).

# **Example 2.39**

\(\begin{vmatrix} 1 & 2 & -1 \\ 2 & 0 & 1 \\ 1 & 1 & -1 \end{vmatrix} = (1) \begin{vmatrix} 0 & 1 \\ 1 & -1 \end{vmatrix} - (2) \begin{vmatrix} 2 & 1 \\ 1 & -1 \end{vmatrix} + (-1) \begin{vmatrix} 2 & 0 \\ 1 & 1 \end{vmatrix} = (0-1) - 2(-2-1) - (2-0) = -1 + 6 - 2 = 3\).

Now, we give a general definition of the determinant of an \(n \times n\) matrix which agrees with the definition we gave above: