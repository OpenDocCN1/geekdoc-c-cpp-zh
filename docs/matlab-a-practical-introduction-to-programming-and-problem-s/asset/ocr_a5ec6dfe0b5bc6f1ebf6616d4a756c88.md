![](bbox=[0.126, 0.123, 0.584, 0.447])

**FIGURE 12.1** Visualizing $2 \times 2$ systems of equations as straight lines

This system of equations in matrix form is:

$$ \begin{bmatrix} 1 & 2 \\ 2 & 2 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 2 \\ 6 \end{bmatrix} $$

We have already seen that the solution is $x = A^{-1} b$, so we can solve this if we can find the inverse of A. One method of finding the inverse for a $2 \times 2$ matrix involves calculating the *determinant* D.

For a $2 \times 2$ matrix

$$ A = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix} $$

the determinant D is defined as:

$$ D = \begin{vmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{vmatrix} = a_{11}a_{22} - a_{12}a_{21} $$

It is written using vertical lines around the coefficients of the matrix, and is defined as the product of the values on the diagonal minus the product of the other two numbers.

For a $2 \times 2$ matrix, the matrix inverse is defined in terms of D as

$$ A^{-1} = \frac{1}{D} \begin{bmatrix} a_{22} & -a_{12} \\ -a_{21} & a_{11} \end{bmatrix} $$

**Note**

If the determinant D is 0, it will not be possible to find the inverse of the matrix A.

The inverse is therefore the result of multiplying the scalar 1/D by every element in the previous matrix. Note that this is not the matrix A, but is determined using the elements from A in the following manner: the values on the diagonal are reversed, and the negation operator is used on the other two values.

For our coefficient matrix,

$$ A = \begin{bmatrix} 1 & 2 \\ 2 & 2 \end{bmatrix}, \quad D = \begin{vmatrix} 1 & 2 \\ 2 & 2 \end{vmatrix} = 1 * 2 - 2 * 2 \text{ or } -2 $$

so

$$ A^{-1} = \frac{1}{1 * 2 - 2 * 2} \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} = \frac{1}{-2} \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} = \begin{bmatrix} -1 & 1 \\ 1 & -1/2 \end{bmatrix} $$

and

$$ \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} -1 & 1 \\ 1 & -1/2 \end{bmatrix} \begin{bmatrix} 2 \\ 6 \end{bmatrix} $$