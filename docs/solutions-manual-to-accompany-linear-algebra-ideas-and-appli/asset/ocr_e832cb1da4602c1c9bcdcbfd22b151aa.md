Give a formula for

\( T^{-1}([y_1, y_2, y_3, y_4, y_5]^t) \)

Then find the \( 5 \times 5 \) matrix \( Q \) such that, for all \( Y \in \mathbb{R}^5 \), \( QY = T^{-1}(Y) \). Check that \( QP = I \).

**Remark.** The preceding exercise demonstrates the general fact that the inverse of a permutation matrix is a permutation matrix. Roughly, this is true because the operation of rearranging the rows of a matrix can always be undone by putting the rows back into their original order. The permutation that puts them back into the original order is the **inverse permutation**. We will not describe this concept in detail.

# 3.4.1 Computer Projects

# EXERCISES

+   1. Would the designers of MATLAB have omitted the \( LU \) decomposition? Certainly not! Enter the matrix \( A \) from Example 1 in the text and give the command [L,U]=lu(A). MATLAB should respond almost immediately with the \( LU \) factorization.

+   2. We commented earlier that the \( LU \) factorization exists only if the matrix can be reduced without row interchanges. What would the lu command in MATLAB do if it came across a matrix that required row interchanges? To investigate this, enter a 3 x 3 upper triangular matrix into MATLAB. (Recall that a matrix is upper triangular if all the entries below the main diagonal are zero.) In order to avoid trivialities, make all the entries on or above the main diagonal nonzero. Call your matrix A. Let

| 0 | 1 | 0 |
|---|---|---|
| 1 | 0 | 0 |
| 0 | 0 | 1 |

In MATLAB, compute B=E*A. How are B and A related? The matrix \( E \) is called a permutation matrix. (See Exercise 3.113 on page 213.)

+   3. The matrix B computed in Exercise 2 cannot be row reduced without interchanging rows. Ask MATLAB to compute [L,U]=B. Note that the \( L \) you get is just the permutation matrix \( E \). Use this to explain why \( LU = B \).

+   4. Enter a 3 x 3 lower triangular, unipotent matrix into MATLAB. (Recall that a triangular matrix is unipotent if all the entries on the main diagonal are 1.) To avoid trivialities, make all the entries below the main diagonal nonzero. Call your