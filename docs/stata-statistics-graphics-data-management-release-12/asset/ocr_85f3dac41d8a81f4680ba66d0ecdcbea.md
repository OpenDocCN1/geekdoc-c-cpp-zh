# [M-5] cholsolve() — Solve AX=B for X using Cholesky decomposition

# Syntax

numeric matrix cholsolve(numeric matrix A, numeric matrix B)
numeric matrix cholsolve(numeric matrix A, numeric matrix B, real scalar tol)
void _cholsolve(numeric matrix A, numeric matrix B)
void _cholsolve(numeric matrix A, numeric matrix B, real scalar tol)

# Description

cholsolve(A, B) solves AX = B and returns X for symmetric (Hermitian), positive-definite A. cholsolve() returns a matrix of missing values if A is not positive definite or if A is singular.

cholsolve(A, B, tol) does the same thing; it allows you to specify the tolerance for declaring that A is singular; see Tolerance under Remarks below.

_cholsolve(A, B) and _cholsolve(A, B, tol) do the same thing except that, rather than returning the solution X, they overwrite B with the solution, and in the process of making the calculation, they destroy the contents of A.

# Remarks

The above functions solve AX = B via Cholesky decomposition and are accurate. When A is not symmetric and positive definite, [M-5] lusolve( ), [M-5] qrsolve( ), and [M-5] svsolve( ) are alternatives based on the LU decomposition, the QR decomposition, and the singular-value decomposition (SVD). The alternatives differ in how they handle singular A. Then the LU-based routines return missing values, whereas the QR-based and SVD-based routines return generalized (least-squares) solutions.

Remarks are presented under the following headings:
Derivation
Relationship to inversion
Tolerance

# Derivation

We wish to solve for X

AX = B (1)

when A is symmetric and positive definite. Perform the Cholesky decomposition of A so that we have A = GG'. Then (1) can be written

GG'X = B (2)