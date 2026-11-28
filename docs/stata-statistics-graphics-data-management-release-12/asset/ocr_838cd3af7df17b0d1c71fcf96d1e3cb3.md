_matpowersym(A, p):
input:
A: n x n
p: 1 x 1
output:
A: n x n

# Diagnostics

matpowersym(A, p) and _matpowersym(A, p) return missing results if A contains missing values.

Also:

+   1. These functions do not check that A is symmetric or Hermitian. If A is a real matrix, only the lower triangle, including the diagonal, is used. If A is a complex matrix, only the lower triangle and the real parts of the diagonal elements are used.

+   2. These functions return a matrix of the same storage type as A. That means that if A is real and A^p cannot be expressed as a real, a matrix of missing values is returned. If you want the generalized solution, code matpowersym(CA(A) , p). This is the same rule as with scalars: (-1)^.5 is missing, but C(-1)^.5 is 1i.

+   3. These functions are guaranteed to return a matrix that is numerically symmetric, Hermitian, or symmetrically if theory states that the matrix should be symmetric, Hermitian, or symmetrically.

Concerning theory, the returned result is not necessarily symmetric (Hermitian). The eigenvalues L of a symmetric (Hermitian) matrix are real. If L:^p are real, then the returned matrix will be symmetric (Hermitian), but otherwise, it will not. Think of a negative eigenvalue and p = .5: this results in a complex eigenvalue for A^p. Then if the original matrix was real (the eigenvectors were real), the resulting matrix will be symmetrically. If the original matrix was complex (the eigenvectors were complex), the resulting matrix will have no special structure.

# Also see

+   [M-5] matexpsym() — Exponentiation and logarithms of symmetric matrices

+   [M-5] eigensystem() — Eigenvectors and eigenvalues

+   [M-4] matrix — Matrix functions