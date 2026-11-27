Solution. From formula (4.2)

| 2 0 1 |   | 4 0 1 |   | 2 0 1 |   | 2 0 1 |
| 3 1 7 | = 2 det | 4 1 7 | - 0 det | 6 1 7 | + 1 det | 6 1 7 |
| 4 5 9 |       | 4 5 9 |       | 4 5 9 |       | 4 5 9 |

= 2 | 1 7 | - 0 | 6 7 | + 1 | 6 1 |
    | 5 9 |     | 4 9 |     | 4 5 |

= 2[(1 · 9) - (5 · 7)] - 0 + [(6 · 5) - (4 · 1)] = -26

In general, the determinant of an \( n \times n \) matrix is defined in terms of determinants of \( (n - 1) \times (n - 1) \) matrices. This type of definition is referred to as an *inductive definition*.

# **Definition 4.1** If \( A \) is any \( n \times n \) matrix, then

\(\det A = a_{11} \det A_{11} - a_{12} \det A_{12} + \cdots + (-1)^{n-1} a_{1n} \det A_{1n} \quad (4.3)\)

where \( A_{ij} \) denotes the matrix obtained from \( A \) by deleting the \( i \)th row and \( j \)th column.

Thus, as in the \( 3 \times 3 \) case, we multiply each entry in the first row by the determinant of the matrix obtained by eliminating the row and column containing the entry. Also, as in the \( 3 \times 3 \) case, we alternately add and subtract the terms. This method of computing determinants is called either the **Laplace expansion** or the **cofactor expansion**.

# EXAMPLE 4.2

Compute

| 1 | 2 | 3 | 4 |
|---|---|---|---|
| 5 | 6 | 7 | 8 |
| 9 | 10 | 11 | 12 |
| 13 | 14 | 15 | 16 |

Solution. We compute

| 6 7 8 |   | 5 7 8 |   | 5 6 8 |   | 5 6 7 |
1 | 10 11 12 | -2 | 9 11 12 | +3 | 9 10 12 | -4 | 9 10 11 |
| 14 15 16 |   | 13 15 16 |   | 13 14 16 |   | 13 14 15 |