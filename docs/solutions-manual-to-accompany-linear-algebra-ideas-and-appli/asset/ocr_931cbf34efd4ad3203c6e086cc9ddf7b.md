It is, of course, a simple matter to compute the spanning and translation vectors for a consistent linear system from the row reduced echelon form of its augmented matrix. Interestingly, we can go the other way: we can compute the entries of the row reduced form from the translation and spanning vectors. Since the translation and spanning vectors do not depend on the particular reduced form used in computing them, it follows that the augmented matrix for a consistent linear system of equations is row equivalent to one, and only one, row reduced echelon form matrix. This argument may be used to prove the following theorem. We do not present a formal proof as this result is not used elsewhere in the text.

# Theorem 1.6 Each m x n matrix A is row equivalent to one, and only one, row reduced echelon form matrix R.

Theorem 1.4 has some very important theoretical consequences. One of the most important is the following:

# Theorem 1.7 (More Unknowns Theorem). A system of linear equations with more unknowns than equations will either fail to have any solutions or will have an infinite number of solutions.

Proof. Consider an echelon form of the augmented matrix. It might look something like the following matrix:

```
[ 0 1 * * * * ]
[ 0 0 0 1 * * ]
[ 0 0 0 0 1 * ]
[ 0 0 0 0 1 * ]
```

There is at most one pivot variable per equation. If there are fewer equations than variables, then there are nonpivot variables. If the system is consistent, the values of these variables may be set arbitrarily, proving the theorem.

We know, of course, that not all systems have solutions. In the following pair of matrices, the matrix on the left is the augmented matrix for a system with no solutions, since the last nonzero row describes the equation 0 = 1. The matrix on the right is the augmented matrix for a system that does have solutions. The last equation says x4 = 1. A system is inconsistent if and only if its augmented matrix has an echelon form with a row describing the equation 0 = a, where a != 0.

```
[ 1 2 -1 4 5 ]   [ 1 2 -1 4 5 ]
[ 0 0 1 2 1 ]   [ 0 0 1 2 1 ]
[ 0 0 0 0 1 ]   [ 0 0 0 1 1 ]
```