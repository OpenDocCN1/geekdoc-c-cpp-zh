b is the column vector of constants,

```
\mathbf{b} = \begin{bmatrix} b_1 \\ b_2 \\ b_3 \end{bmatrix}
```

and x is the column vector of unknowns,

```
\mathbf{x} = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}
```

Recall the definition of matrix multiplication (Equation A16) to convince yourself that Equations A28 and A29 are equivalent. Also, realize that Equation A29 contains a valid matrix multiplication because the number of columns, n, of the first matrix A is equal to the number of rows, n, of the column vector, x.

Part of Chapter 7 is devoted to solving Equation A29 for x. A formal way to obtain a solution using matrix algebra is to multiply each side of the equation by the inverse of A to yield

```
\mathbf{A}^{-1} \cdot \mathbf{Ax} = \mathbf{A}^{-1} \mathbf{b}
```

Because A^-1 * A equals the identity matrix, Equation A33 becomes

```
\mathbf{x} = \mathbf{A}^{-1} \mathbf{b}
```

Therefore, the equation has been solved for x. This is another example of how the inverse plays a role in matrix algebra that is similar to division. It should be noted that this is not a very efficient way to solve a system of equations. Thus, other approaches are employed in numerical algorithms. However, as discussed elsewhere (Chapra and Canale 2022), the matrix inverse itself has great value in the engineering and scientific analyses of such systems.

Finally, we will sometimes find it useful to augment A with b. For example, if n = 3, this results in a 3 x 4-dimensional matrix:

```
\left[ \begin{array}{ccc|c} a_{11} & a_{12} & a_{13} & b_1 \\ a_{21} & a_{22} & a_{23} & b_2 \\ a_{31} & a_{32} & a_{33} & b_3 \end{array} \right]
```

Expressing the equations in this form is useful because several of the techniques for solving linear systems perform identical operations on a row of coefficients and the corresponding right-hand-side constant. When the equations are expressed as in Equation A35, these operations can be performed once on an individual row of the augmented matrix rather than separately on the coefficient matrix and the right-hand-side vector.