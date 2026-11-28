# Define

Z = G'X (3)

Then (2) can be rewritten

GZ = B (4)

It is easy to solve (4) for Z because G is a lower-triangular matrix. Once Z is known, it is easy to solve (3) for X because G' is upper triangular.

# Relationship to inversion

See Relationship to inversion in [M-5] lusolve() for a discussion of the relationship between solving the linear system and matrix inversion.

# Tolerance

The default tolerance used is

\eta = \frac{(1e-13) * trace(abs(G))}{n}

where G is the lower-triangular Cholesky factor of A; n x n. A is declared to be singular if cholsolve() (see [M-5] cholsolve() ) finds that A is not positive definite, or if A is found to be positive definite, if any diagonal element of G is less than or equal to \eta. Mathematically, positive definiteness implies that the matrix is not singular. In the numerical method used, two checks are made: cholsolve() makes one and then the \eta rule is applied to ensure numerical stability in the use of the result cholsolve() returns.

If you specify tol > 0, the value you specify is used to multiply \eta. You may instead specify tol <= 0 and then the negative of the value you specify is used in place of \eta; see [M-1] tolerance.

See [M-5] lusolve() for a detailed discussion of the issues surrounding solving nearly singular systems. The main point to keep in mind is that if A is ill conditioned, then small changes in A or B can lead to radically large differences in the solution for X.

# Conformability

cholsolve(A, B, tol):

input:
  A: n x n
  B: n x k
  tol: 1 x 1 (optional)
result:
  n x k

_cholsolve(A, B, tol):

input:
  A: n x n
  B: n x k
  tol: 1 x 1 (optional)
output:
  A: 0 x 0
  B: n x k