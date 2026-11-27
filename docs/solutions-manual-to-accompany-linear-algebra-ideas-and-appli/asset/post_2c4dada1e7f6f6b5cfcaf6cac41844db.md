
It is sometimes useful to carry the elimination process beyond echelon form. In the matrix $R$ in formula (1.25) on page 47, we may make the entries above the pivot entry equal to zero by subtracting the second row from the row above it, getting

| 1 | 0 | 2 | 2 | -1 |
|---|---|---|---|---|
| 0 | 1 | -1 | -1 | 1 |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 |

(1.31)

This matrix is in row reduced echelon form (or “reduced form” for short).

## Definition 1.13

A matrix $A$ is in **row reduced echelon form (RREF)** if all the following conditions hold:

- 1. A is in echelon form.
- 2. All the pivot entries of $A$ are 1.
- 3. All the entries above the pivots are 0.

The first two matrices in Example 1.9 are in reduced form, the third is not: it has nonzero entries above the pivot in the third row. Also, the pivots in the first and third rows are not 1.

It is clear from Theorem 1.4 that any matrix is row equivalent with a row reduced matrix: we can reduce each pivot entry to 1 by dividing each nonzero row by the value of its first nonzero entry. We can then reduce the entries above each pivot entry to zero by subtracting multiples of the row containing the pivot entry from the higher rows. The advantage of reduced form is that the answer may be obtained directly, without back substitution. Thus, the first row of the preceding matrix tells us that $x = -1 - 2z - 2w$ and the second tells us that $y = 1 + z + w$.

Example 1.10 demonstrates most of the “wrinkles” that can occur in reducing a matrix to row reduced echelon form.

## EXAMPLE 1.10

Bring the following matrix into echelon and reduced echelon form.

| 1 | -1 | 1 | 3 | 0 | 3 | 6 |
|---|---|---|---|---|---|---|
| 2 | -2 | 2 | 6 | 0 | 1 | 7 |
| -1 | 1 | 1 | -1 | -2 | 0 | 1 |
| 4 | -4 | 1 | 9 | 3 | 0 | 6 |

(1.32)

Solution. We begin by eliminating the first variable from the equations below the first equation:

```
[ 1 -1 1 3 0 3 6 ]
[ 0 0 0 0 0 -5 -5 ]
[ 0 0 2 2 -2 3 7 ]
[ 0 0 -3 -3 3 -12 -18 ]
R_2 \to R_2 - 2R_1
R_3 \to R_3 + R_1
R_4 \to R_4 - 4R_1
```

```
[ 1 -1 1 3 0 3 6 ]
[ 0 0 1 1 -1 4 6 ]
[ 0 0 2 2 -2 3 7 ]
[ 0 0 0 0 0 -5 -5 ]
R_4 \to R_4/(-3)
R_2 \leftrightarrow R_4
```

```
[ 1 -1 1 3 0 3 6 ]
[ 0 0 1 1 -1 4 6 ]
[ 0 0 2 2 -2 3 7 ]
[ 0 0 0 0 0 -5 -5 ]
R_3 \to R_3 - 2R_2
```

```
[ 1 -1 1 3 0 3 6 ]
[ 0 0 1 1 -1 4 6 ]
[ 0 0 0 0 0 -5 -5 ]
[ 0 0 0 0 0 -5 -5 ]
R_4 \to R_4 - R_3
R_3 \to R_3/(-5)
```

This is the echelon form. In producing the reduced echelon form, it is usually most efficient to begin with the last nonzero row and work from the bottom up. Thus, we subtract multiples of row 3 from the rows above it, yielding

```
[ 1 -1 1 3 0 0 3 ]
[ 0 0 1 1 -1 0 2 ]
[ 0 0 0 0 0 1 1 ]
[ 0 0 0 0 0 0 0 ]
R_2 \to R_2 - 4R_3
R_1 \to R_1 - 3R_3
```

Next, we subtract row 2 from row 1. This is the reduced echelon form.

```
[ 1 -1 0 2 1 0 1 ]
[ 0 0 1 1 -1 0 2 ]
[ 0 0 0 0 0 1 1 ]
[ 0 0 0 0 0 0 0 ]
R_1 \to R_1 - R_2
```

It is, of course, a simple matter to compute the spanning and translation vectors for a consistent linear system from the row reduced echelon form of its augmented matrix. Interestingly, we can go the other way: we can compute the entries of the row reduced form from the translation and spanning vectors. Since the translation and spanning vectors do not depend on the particular reduced form used in computing them, it follows that the augmented matrix for a consistent linear system of equations is row equivalent to one, and only one, row reduced echelon form matrix. This argument may be used to prove the following theorem. We do not present a formal proof as this result is not used elsewhere in the text.

## Theorem 1.6

Each $m \times n$ matrix $A$ is row equivalent to one, and only one, row reduced echelon form matrix $R$.

Theorem 1.4 has some very important theoretical consequences. One of the most important is the following:

## Theorem 1.7 (More Unknowns Theorem)

A system of linear equations with more unknowns than equations will either fail to have any solutions or will have an infinite number of solutions.

Proof. Consider an echelon form of the augmented matrix. It might look something like the following matrix:

```
[ 0 1 * * * * ]
[ 0 0 0 1 * * ]
[ 0 0 0 0 1 * ]
[ 0 0 0 0 1 * ]
```

There is at most one pivot variable per equation. If there are fewer equations than variables, then there are nonpivot variables. If the system is consistent, the values of these variables may be set arbitrarily, proving the theorem.

We know, of course, that not all systems have solutions. In the following pair of matrices, the matrix on the left is the augmented matrix for a system with no solutions, since the last nonzero row describes the equation 0 = 1. The matrix on the right is the augmented matrix for a system that does have solutions. The last equation says $x_4 = 1$. A system is inconsistent if and only if its augmented matrix has an echelon form with a row describing the equation 0 = $a$, where $a \neq 0$.

```
[ 1 2 -1 4 5 ]   [ 1 2 -1 4 5 ]
[ 0 0 1 2 1 ]   [ 0 0 1 2 1 ]
[ 0 0 0 0 1 ]   [ 0 0 0 1 1 ]
```

## EXAMPLE 1.11

Find conditions on $a, b, c,$ and $d$ for the following system to be consistent:

```
x + y + 2z + w = a
3x - 4y + z + w = b
4x - 3y + 3z + 2w = c
5x - 2y + 5z + 3w = d
```

Solution. We reduce the augmented matrix:

```
[ 1 1 2 1 a ]
[ 3 -4 1 1 b ]
[ 4 -3 3 2 c ]
[ 5 -2 5 3 d ]
```

```
[ 1 1 2 1 a ]       R2 -> R2 - 3R1
[ 0 -7 -5 -2 b - 3a ] R3 -> R3 - 4R1
[ 0 -7 -5 -2 c - 4a ] R4 -> R4 - 5R1
[ 0 -7 -5 -2 d - 5a ]
```

```
[ 1 1 2 1 a ]       R3 -> R3 - R2
[ 0 -7 -5 -2 b - 3a ] R4 -> R4 - R2
[ 0 0 0 0 c - a - b ]
[ 0 0 0 0 d - 2a - b ]
```

To avoid inconsistencies, we require $c - a - b = 0$ and $d - 2a - b = 0$.

Now that we have an efficient way of solving systems, we can deal much more effectively with some of the issues discussed in Section 1.1, as the next example demonstrates.

## EXAMPLE 1.12

Decide whether or not the vector $B$ belongs to the span of the vectors $X_1, X_2,$ and $X_3$ below.

```
B = [13, -16, 1]', X1 = [2, -3, 1]', X2 = [-1, 1, 1]', X3 = [-3, 4, 0]'
```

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

## Spanning in Polynomial Spaces

## EXAMPLE 1.13

Write the polynomial \( q(x) = -3 + 14x^2 \) as a linear combination of the polynomials

- \( p_1(x) = 2 - x + 3x^2 \)
- \( p_2(x) = 1 + x + x^2 \)
- \( p_3(x) = -5 + 4x + x^2 \)

Solution. We seek constants \( a \), \( b \), and \( c \) such that

\( a(2 - x + 3x^2) + b(1 + x + x^2) + c(-5 + 4x + x^2) = -3 + 14x^2 \)
\( 2a - b + 5c + (-a + b + 4c)x + (3a + b + c)x^2 = -3 + 14x^2 \)

Equating the coefficients of like powers of x, we see that this is equivalent to the system of equations

```
2a + b - 5c = -3
-a + b + 4c = 0
3a + b + c = 14
```

that has augmented matrix

```
[ 2   1  -5  -3 ]
[ -1  1   4   0 ]
[ 3   1   1  14 ]
```

We reduce, obtaining

```
[ 1  0  0   5 ]
[ 0  1  0  -3 ]
[ 0  0  1   2 ]
```

Hence, a = 5, b = -3, and c = 2. As a check on our work, we compute

```
5(2 - x + 3x^2) - 3(1 + x + x^2) + 2(-5 + 4x + x^2) = -3 + 14x^2
```

as desired.

## EXAMPLE 1.14

Show that the span of the polynomials p1(x), p2(x), and p3(x) from Example 1.13 is the space P2 of all polynomials of degree $\le 2$.

Solution. We must show that every polynomial q(x) = u + vx + wx^2 is a linear combination of the p1(x)—that is, there are scalars a, b, and c such that

```
ap1(x) + bp2(x) + cp3(x) = q(x) (1.33)
```

Reasoning as in Example 1.13, we see that this equation is equivalent to the system

```
2a + b - 5c = u
-a + b + 4c = v
3a + b + c = w
```
