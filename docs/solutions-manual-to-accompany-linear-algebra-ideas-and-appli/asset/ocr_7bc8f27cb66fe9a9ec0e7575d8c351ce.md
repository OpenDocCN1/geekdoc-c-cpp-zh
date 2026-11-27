3.88 We know that only square matrices can be invertible. We also know that if a square matrix has a right inverse, the right inverse is also a left inverse. It is possible, however, for a non square matrix to have either a right inverse or a left inverse (but not both). Parts (a)-(d) explore these possibilities.

+   (a) ✓ For the given matrix A find a 3 x 2 matrix B such that AB = I, where I is the 2 x 2 identity matrix. [Hint: If B1 and B2 are the columns of B, then ABj = Ij.]

```
\[ A = \begin{bmatrix} 1 & 2 & 1 \\ 1 & 1 & 1 \end{bmatrix} \]
```

+   (b) Suppose that A is any 2 x 3 matrix with rank 2. Prove that A has a right inverse. [Hint: Is the equation AX = B solvable for all B \in R^2?]

+   (c) ✓ Show conversely that if A is a 2 x 3 matrix that has a right inverse, then A has rank 2.

+   (d) Under what circumstances does an m x n matrix have a right inverse? State your condition in terms of rank and prove your answer.

3.89 For A' as shown, find a matrix B' with B'A' = I, where I is the 2 x 2 identity matrix. (The answer to Exercise 3.88, a might help.) Under what circumstances does an m x n matrix have a left inverse? Prove your answer.

```
\[ A' = \begin{bmatrix} 1 & 1 \\ 2 & 1 \\ 1 & 1 \end{bmatrix} \]
```

3.90 Without using the result from Exercise 3.88, prove that if A is an m x n matrix that has a right inverse, then the equation AX = B has a solution for all B \in R^m.

3.91 ✓ Without using the result of Exercise 3.89, prove that if A is an m x n matrix that has a left inverse, the nullspace of A is zero.

3.92 Let C be the 3 x 3 matrix shown. Let A and B be, respectively, the indicated 3 x 2 and 2 x 3 matrices such that AB = C. In this exercise we explore a few of the numerous ways of seeing that C cannot be invertible.

```
\[ AB = \begin{bmatrix} 1 & 1 \\ 2 & 0 \\ 0 & -3 \end{bmatrix} \begin{bmatrix} 1 & 0 & 1 \\ -2 & 1 & 0 \end{bmatrix} = \begin{bmatrix} -1 & 1 & 1 \\ 2 & 1 & 2 \\ 6 & -3 & 0 \end{bmatrix} = C \]
```

+   (a) Since the columns of B are three vectors in R^2, they cannot be linearly independent. Express one of them as a linear combination of the other two. Show that the columns of C satisfy the same dependency relation.