
## EXAMPLE 19.15 (Cont.)

Matrix P below shows the selling price and the profit for each type of chip.

| Chip | Selling Price | Profit |
|---|---|---|
| 286 | 25 | 10 |
| 386 | 35 | 13 |
| 486 | 52 | 17 |
| 586 | 97 | 33 |

- (a) How much money in sales did each warehouse generate during this month?
- (b) How much profit did each warehouse make?

SOLUTION Since matrix S is a 3 × 4 matrix and P is a 4 × 2, we can determine the solution from the 3 × 2 matrix that results when we multiply SP.

\[
SP =
\begin{bmatrix}
270 & 2130 & 3210 & 265 \\
1120 & 4230 & 3124 & 75 \\
320 & 3126 & 2743 & 1012
\end{bmatrix}
\begin{bmatrix}
25 & 10 \\
35 & 13 \\
52 & 17 \\
97 & 33
\end{bmatrix}
\]

| | Sales | Profit |
|---|---|---|
| Warehouse A | 273,925 | 93,705 |
| Warehouse B | 345,773 | 121,773 |
| Warehouse C | 358,210 | 123,865 |

From this matrix we can see, for example, that Warehouse A sold $273,925 in chips for a profit of $93,705.

## EXERCISE SET 19.2

In Exercises 1–10, find the indicated products.

- 1. \(\begin{bmatrix}2&3\\1&-4\end{bmatrix}\begin{bmatrix}4&-3\\6&-5\end{bmatrix}\)
- 2. \(\begin{bmatrix}1&-2&4\end{bmatrix}\begin{bmatrix}3\\9\\-7\end{bmatrix}\)
- 3. \(\begin{bmatrix}5&1&6&2\end{bmatrix}\begin{bmatrix}2\\9\\-8\\3\end{bmatrix}\)
- 4. \(\begin{bmatrix}2&3&1\\-4&2&0\end{bmatrix}\begin{bmatrix}4&1\\-5&2\\3&0\end{bmatrix}\)
- 5. \(\begin{bmatrix}1&2&4\\2&3&6\end{bmatrix}\begin{bmatrix}5&-7&4\\4&-6&0\\-4&2&1\end{bmatrix}\)
- 6. \(\begin{bmatrix}4&7\\2&3\\6&2\\9&1\end{bmatrix}\begin{bmatrix}3&7&6&1&-5\\4&-3&2&0&10\end{bmatrix}\)
- 7. \(\begin{bmatrix}1&2&3\\6&5&4\\-1&0&2\end{bmatrix}\begin{bmatrix}9&8&7\\-2&-3&-1\\0&1&0\end{bmatrix}\)
- 8. \(\begin{bmatrix}9&8&7\\-2&3&-1\\0&1&0\end{bmatrix}\begin{bmatrix}1&2&3\\6&5&4\\-1&0&2\end{bmatrix}\)

- 9. \(\begin{bmatrix} 3 & 4 & -2 \\ 7 & 8 & 10 \end{bmatrix} \begin{bmatrix} 0 & 4 & 1 \\ 1 & 0 & 2 \\ 8 & -1 & 0 \end{bmatrix}\)

- 10. \(\begin{bmatrix} 1 & 2 & -1 \\ 2 & -1 & 3 \end{bmatrix} \begin{bmatrix} 0 & 1 & 0 & 2 \\ 1 & 0 & 2 & -1 \\ 3 & 4 & -1 & 0 \end{bmatrix}\)

In Exercises 11-20, use matrices A, B, and C to determine the indicated answer, where

\(A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}, B = \begin{bmatrix} 3 & 6 \\ 2 & 5 \end{bmatrix}, \text{ and } C = \begin{bmatrix} 4 & -2 \\ -6 & 2 \end{bmatrix}.\)

- 11. AB
- 12. BA
- 13. AC
- 14. BC
- 15. A(BC)
- 16. (AB)C
- 17. A(B + C)
- 18. (B + C)A
- 19. (2A)(3B)
- 20. (2A + \frac{1}{3}C)B

Solve Exercises 21-29.

- 21. Suppose \(A = \begin{bmatrix} 2 & 10 \\ 3 & 15 \end{bmatrix}\) and \(B = \begin{bmatrix} -10 & 25 \\ 2 & -5 \end{bmatrix}\). What is AB? Can you conclude that if AB = 0, then either A = 0 or B = 0?
- 22. If \(\begin{bmatrix} 2 & x \\ y & 5 \end{bmatrix} \begin{bmatrix} 4 & 6 \\ 9 & -1 \end{bmatrix} = \begin{bmatrix} 35 & 9 \\ 49 & 1 \end{bmatrix}\), determine x and y.
- 23. **Business** A computer supply company has its inventory of four types of computer processors in three warehouses. One month it had the following sales:

| Chip type | 2 GHz | 2.5 GHz | 2.8 GHz | 3.1 GHz |
| :--- | :--- | :--- | :--- | :--- |
| Warehouse A | 270 | 2,130 | 3,210 | 265 |
| Warehouse B | 1,120 | 4,230 | 3,124 | 75 |
| Warehouse C | 320 | 3,126 | 2,743 | 1,012 |

The 2-GHz processors sell for $85, the 2.5-GHz processors sell for $180, the 2.8-GHz processors sell for $375, and the 3.1-GHz processors sell for $725. How much money in sales did each warehouse generate during this month?

- 24. **Construction** A contractor builds three sizes of houses (ranch, bi-level, and two story) in two different models, A and B. The contractor plans to build 100 new homes in a subdivision. Matrix P shows the number of each type of house planned for the subdivision.

\[
P =
\begin{array}{c|ccc}
 & \text{Ranch} & \text{Bi-level} & \text{Two story} \\
\hline
\text{Model A} & 30 & 20 & 15 \\
\text{Model B} & 10 & 10 & 15
\end{array}
\]

The amounts of each type of exterior material needed for each house are shown in matrix A. Here, concrete is in cubic yards, lumber in 1,000 board feet, bricks in 1,000s, and shingles in units of 100 ft².

\[
A =
\begin{array}{c|cccc}
 & \text{Concrete} & \text{Lumber} & \text{Bricks} & \text{Shingles} \\
\hline
\text{Ranch} & 10 & 2 & 2 & 3 \\
\text{Bi-level} & 15 & 3 & 4 & 4 \\
\text{Two story} & 25 & 5 & 6 & 3
\end{array}
\]

The cost of each of the units for each kind of material is given by matrix C.

| Cost per unit |  |
|---|---|
| Concrete | 25 |
| Lumber | 210 |
| Brick | 75 |
| Shingles | 40 |

\(C = [25 \ldots]\)

- (a) How much of each type of material will the contractor need for each house model?
- (b) What will it cost to build each size of house?
- (c) What will it cost to build each house model?
- (d) What will it cost to build the entire subdivision?

- 25. Physics The Pauli spin matrices in quantum mechanics are A = [ 0 1 ; 1 0 ], B = [ 0 -i ; i 0 ], and C = [ 1 0 ; 0 -1 ] where i = √-1. Show that A² = B² = C² = I, where I = [ 1 0 ; 0 1 ].
- 26. Physics Show that the Pauli spin matrices anticommute. That is, show that AB = -BA, AC = -CA, and BC = -CB.
- 27. Physics The commutator of two matrices P and Q is PQ - QP. For the Pauli spin matrices, show that (a) the commutator of A and B is 2iA, (b) the commutator of A and C is -2iB, and (c) the commutator of B and C is 2iA, where i = √-1.
- 28. Show, by multiplying the matrices, that the following equation represents an ellipse: [ x y ] [ 5 -7 ; 7 3 ] [ x ; y ] = [ 30 ].
- 29. Cartography A figure defined by the four points P₁(x₁, y₁), P₂(x₂, y₂), P₃(x₃, y₃), and P₄(x₄, y₄) is rotated through an angle θ by using the product [ x₁ y₁ ; x₂ y₂ ; x₃ y₃ ; x₄ y₄ ] = [ cos θ sin θ ; -sin θ cos θ ].

  - (a) Find the resulting matrix if the points P₁(1, 2), P₂(5, 4), P₃(-2, 7), and P₄(-1, -5) are rotated through an angle θ = π.
  - (b) Find the resulting matrix if the points P₁(1, 2), P₂(5, 4), P₃(-2, 7), and P₄(-1, -5) are rotated through an angle θ = π/2.
  - (c) What product would be used if five points P₁(x₁, y₁), P₂(x₂, y₂), P₃(x₃, y₃), P₄(x₄, y₄), and P₅(x₅, y₅) were rotated through an angle θ?

## [ IN YOUR WORDS ]

- 30. The text states that the commutative law does not hold for the multiplication of matrices.
  - (a) If \( A = \begin{bmatrix} 5 & 4 & 2 \\ 1 & 2 & 5 \\ 6 & 8 & 9 \end{bmatrix} \) and \( B = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 1 & 2 \\ 7 & 2 & 0 \end{bmatrix} \), does \( AB = BA \)? Explain why or why not.
  - (b) If \( C = \begin{bmatrix} 2 & 5 \\ 3 & 4 \end{bmatrix} \) and \( D = \begin{bmatrix} 5 & 4 \\ -2 & 0 \end{bmatrix} \), does \( CD = DC \)? Explain why or why not.

- 31. Describe how to multiply two matrices on your calculator.

## 19.3 INVERSES OF MATRICES

One use of matrices is to help solve a system of linear equations. For example, if you had the system of linear equations

\[
\begin{cases} a_1x_1 + a_2x_2 + a_3x_3 = k_1 \\ b_1x_1 + b_2x_2 + b_3x_3 = k_2 \\ c_1x_1 + c_2x_2 + c_3x_3 = k_3 \end{cases}
\]

you could write these as the matrices:

\[
\begin{bmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ c_1 & c_2 & c_3 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} = \begin{bmatrix} k_1 \\ k_2 \\ k_3 \end{bmatrix}
\]

Another way to look at this would be to let the coefficients of the linear equations be represented by the matrix

\[
A = \begin{bmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ c_1 & c_2 & c_3 \end{bmatrix}
\]

If X represents the column vector of variables, and K represents the column vector of constants, you have

\[
X = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} \text{ and } K = \begin{bmatrix} k_1 \\ k_2 \\ k_3 \end{bmatrix}
\]

and the system of equations could be represented by \( AX = K \).

With normal equations you could divide both sides by A to get the values of X, but these are matrices and there is no commutative law for multiplication. We will return to this dilemma after we introduce a new matrix.

In Section 19.2, we introduced matrix multiplication. A square \( n \times n \) matrix with a 1 in each position of the main diagonal and zeros elsewhere is called the \( n \times n \) identity matrix and is denoted as \( I_n \). Thus,

\[
I_2 = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \text{ and } I_3 = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}
\]

are both identity matrices.

If the size of the identity matrix is understood, we simply write \(I\).

Now, back to our problem of \(AX = K\). What we need is a matrix \(A^{-1}\), where \(A^{-1}A = I\). We would then find that

\[
X = A^{-1}K
\]

When \(A\) is an \(n \times n\) matrix, then \(A\) is an invertible or nonsingular matrix, if there exists another \(n \times n\) matrix, \(A^{-1}\), where

\[
A^{-1}A = AA^{-1} = I
\]

If \(A^{-1}\) exists, it is called the inverse of matrix A. A matrix is called a singular matrix if it does not have an inverse.

There are two procedures for finding the inverse of a matrix. The first method may be easier on \(2 \times 2\) matrices.

### STEPS FOR FINDING THE INVERSE OF A 2 x 2 MATRIX

If \(A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}\) is a \(2 \times 2\) matrix, then use the following four steps to determine \(A^{-1}\):

- 1. Interchange the elements on the main diagonal.
- 2. Change the signs of the elements that are not on the main diagonal.
- 3. Find the determinant of the original matrix.
- 4. Divide each element at the end of Step 2 by the determinant of the original matrix.

**NOTE** Symbolically, we can summarize the four steps for finding the inverse of a \(2 \times 2\) matrix as

\[
A^{-1} = \frac{1}{ad-bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}
\]

### EXAMPLE 19.16

Find the inverse of the matrix \(A = \begin{bmatrix} 1 & 2 \\ 4 & 10 \end{bmatrix}\).

### SOLUTION

Step 1: \(\begin{bmatrix} 10 & 2 \\ 4 & 1 \end{bmatrix}\) Interchange elements on main diagonal.
