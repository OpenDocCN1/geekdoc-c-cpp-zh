Solution. The vector \( B \) belongs to the span if there exist constants \( x \), \( y \), and \( z \) such that

\( x \begin{bmatrix} 2 \\ -3 \\ 1 \end{bmatrix} + y \begin{bmatrix} -1 \\ 1 \\ 1 \end{bmatrix} + z \begin{bmatrix} -3 \\ 4 \\ 0 \end{bmatrix} = \begin{bmatrix} 13 \\ -16 \\ 1 \end{bmatrix} \)

We simplify the left side of this equality and equate coefficients, obtaining the system

2x - y - 3z = 13
-3x + y + 4z = -16
x + y = 1

The augmented matrix for this system is

\( \begin{bmatrix} 2 & -1 & -3 & 13 \\ -3 & 1 & 4 & -16 \\ 1 & 1 & 0 & 1 \end{bmatrix} \)

We now reduce this matrix, obtaining

\( \begin{bmatrix} 1 & 0 & -1 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} \)

This matrix represents an inconsistent system, showing that \( B \) is not in the span of the \( X_i \).

# Spanning in Polynomial Spaces

# EXAMPLE 1.13

Write the polynomial \( q(x) = -3 + 14x^2 \) as a linear combination of the polynomials

+   - \( p_1(x) = 2 - x + 3x^2 \)
+   - \( p_2(x) = 1 + x + x^2 \)
+   - \( p_3(x) = -5 + 4x + x^2 \)

Solution. We seek constants \( a \), \( b \), and \( c \) such that

\( a(2 - x + 3x^2) + b(1 + x + x^2) + c(-5 + 4x + x^2) = -3 + 14x^2 \)
\( 2a - b + 5c + (-a + b + 4c)x + (3a + b + c)x^2 = -3 + 14x^2 \)