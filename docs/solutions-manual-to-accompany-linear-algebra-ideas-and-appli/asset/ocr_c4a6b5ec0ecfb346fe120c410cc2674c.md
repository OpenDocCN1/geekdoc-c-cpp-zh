# True-False Questions: Justify your answers.

2.20 Suppose that A is a 3 x 5 matrix such that the vectors X = [1, 1, 1, 1, 1]', Y = [0, 1, 1, 1, 1]', and Z = [0, 0, 1, 1, 1]' belong to the nullspace of A. Classify the following statements as true or false.
(a) The rows of A are dependent.
(b) AX = B has a solution for all B \in R^3.
(c) The solution to AX = B, when it exists, is unique.

2.21 Suppose that A is an m x n matrix such that AX = B has a solution for all B \in R^m. Then the solution to AX = B', when it exists, is unique.

2.22 Suppose that A is an m x n matrix such that the solution to AX = B', when it exists, is unique. Then AX = B has a solution for all B \in R^m.

2.23 Suppose that A is an m x n matrix such that AX = B has a solution for all B \in R^m. Then the equation AX = B' has a solution for all B' \in R^m.

2.24 The following matrix has a set of three linearly independent columns:
```
[ 1  2  -4   5  -7   6 ]
[ -3 2 -17  33  11   7 ]
[ -2 -4 -21  38   4  13 ]
```

2.25 Suppose that A is a 3 x 7 matrix such that the equation AX = B is solvable for all B in R^3. Then A has rank 3.

2.26 Suppose that A is a 4 x 9 matrix such that the column space of A is a line in R^4. Then every row of A is a multiple of the first row of A provided that the first row is nonzero.

2.27 Suppose that A is a matrix for which the column space and nullspace are both two-dimensional. Then A must be a 4 x 4 matrix.

# EXERCISES

2.64 For the matrix A, decide whether the given row vectors B and C belong to the row space.
A = [
[ 2  1  3  1 ]
[ 1  1  3  0 ]
[ 0  1  2  1 ]
[ 3  3  8  2 ]
], B = [4, 1, 2, 5], C = [1, 2, 3, 4]

2.65 For the matrix A in Exercise 2.64:
(a) Compute the reduced echelon form R of A.
(b) Use R to find a basis for the row space of A.
(c) Express each row of A as a linear combination of these basis elements.
(d) Do the columns of R span the column space of A? Explain.
(e) Check (by row reduction) that rank A = rank A'.