
## [M-5] matexpsym() — Exponentiation and logarithms of symmetric matrices

### Syntax

```
numeric matrix  matexpsym(numeric matrix A)
numeric matrix  matlogsym(numeric matrix A)

void            _matexpsym(numeric matrix A)
void            _matlogsym(numeric matrix A)
```

### Description

matexpsym(A) returns the matrix exponential of the symmetric (Hermitian) matrix A.

matlogsym(A) returns the matrix natural logarithm of the symmetric (Hermitian) matrix A.

_matexpsym(A) and _matlogsym(A) do the same thing as matexpsym() and matlogsym(), but instead of returning the result, they store the result in A.

### Remarks

Do not confuse matexpsym(A) with exp(A), nor matlogsym(A) with log(A).

matexpsym(2*matlogsym(A)) produces the same result as A*A. exp() and log() return elementwise results.

Exponentiated results and logarithms are obtained by extracting the eigenvectors and eigenvalues of A, performing the operation on the eigenvalues, and then rebuilding the matrix. That is, first X and L are found such that

AX = X * diag(L)                                          (1)

For symmetric (Hermitian) matrix A, X is orthogonal, meaning X'X = XX' = I. Thus

A = X * diag(L) * X'                                      (2)

matexpsym(A) is then defined

A = X * diag(exp(L)) * X'                                 (3)

and matlogsym(A) is defined

A = X * diag(log(L)) * X'                                 (4)

(1) is obtained via symeigensystem(); see [M-5] eigensystem().

### Conformability

| Function | Input | Output |
|---|---|---|
| matexpsym(A), matlogsym(A) | A: n x n | result: n x n |
| _matexpsym(A), _matlogsym(A) | input: A: n x n | output: A: n x n |

### Diagnostics

matexpsym(A), matlogsym(A), _matexpsym(A), and _matlogsym(A) return missing results if A contains missing values.

Also:

- 1. These functions do not check that A is symmetric or Hermitian. If A is a real matrix, only the lower triangle, including the diagonal, is used. If A is a complex matrix, only the lower triangle and the real parts of the diagonal elements are used.
- 2. These functions return a matrix of the same storage type as A.

For matlogsym(A), this means that if A is real and the result cannot be expressed as a real, a matrix of missing values is returned. If you want the generalized solution, code matlogsym(C(A)). This is the same rule as with scalars: log(-1) evaluates to missing, but log(C(-1)) is 3.14159265i.

- 3. These functions are guaranteed to return a matrix that is numerically symmetric, Hermitian, or symmetric if theory states that the matrix should be symmetric, Hermitian, or symmetric. See [M-5] matpowersym() for a discussion of this issue.

For the functions here, real function exp(x) is defined for all real values of x (ignoring overflow), and thus the matrix returned by matexpsym() will be symmetric (Hermitian).

The same is not true for matlogsym(). log(x) is not defined for x = 0, so if any of the eigenvalues of A are 0 or very small, a matrix of missing values will result. Also, log(x) is complex for x < 0, and thus if any of the eigenvalues are negative, the resulting matrix will be (1) missing if A is real stored as real, (2) symmetric if A contains reals stored as complex, and (3) general if A is complex.

### Also see

- [M-5] matpowersym() — Powers of a symmetric matrix
- [M-5] eigensystem() — Eigenvectors and eigenvalues
- [M-4] matrix — Matrix functions

## [M-5] matpowersym() — Powers of a symmetric matrix

### Syntax

```
numeric matrix matpowersym(numeric matrix A, real scalar p)
void _matpowersym(numeric matrix A, real scalar p)
```

### Description

matpowersym(A, p) returns A^p for symmetric matrix or Hermitian matrix A. The matrix returned is real if A is real and complex if A is complex.
_matpowersym(A, p) does the same thing, but instead of returning the result, it stores the result in A.

### Remarks

Do not confuse matpowersym(A, p) and A :^ p. If p==2, the first returns A*A and the second returns A with each element squared.

Powers can be positive, negative, integer, or noninteger. Thus matpowersym(A, .5) is a way to find the square-root matrix R such that R*R==A, and matpowersym(A, -1) is a way to find the inverse. For inversion, you could obtain the result more quickly using other routines.

Powers are obtained by extracting the eigenvectors and eigenvalues of A, raising the eigenvalues to the specified power, and then rebuilding the matrix. That is, first X and L are found such that

AX = X * diag(L) (1)

For symmetric (Hermitian) matrix A, X is orthogonal, meaning X'X = XX' = I. Thus

A = X * diag(L)X' (2)

A^p is then defined

A = X * diag(L:^p) * X' (3)

(1) is obtained via symeigensystem(); see [M-5] eigensystem().

### Conformability

| Function | Input | Output |
|---|---|---|
| matpowersym(A, p) | A: n x n, p: 1 x 1 | result: n x n |
| _matpowersym(A, p) | input: A: n x n, p: 1 x 1 | output: A: n x n |

### Diagnostics

matpowersym(A, p) and _matpowersym(A, p) return missing results if A contains missing values.

Also:

- 1. These functions do not check that A is symmetric or Hermitian. If A is a real matrix, only the lower triangle, including the diagonal, is used. If A is a complex matrix, only the lower triangle and the real parts of the diagonal elements are used.
- 2. These functions return a matrix of the same storage type as A. That means that if A is real and A^p cannot be expressed as a real, a matrix of missing values is returned. If you want the generalized solution, code matpowersym(C(A), p). This is the same rule as with scalars: (-1)^.5 is missing, but C(-1)^.5 is 1i.
- 3. These functions are guaranteed to return a matrix that is numerically symmetric, Hermitian, or symmetric if theory states that the matrix should be symmetric, Hermitian, or symmetric.

Concerning theory, the returned result is not necessarily symmetric (Hermitian). The eigenvalues L of a symmetric (Hermitian) matrix are real. If L:^p are real, then the returned matrix will be symmetric (Hermitian), but otherwise, it will not. Think of a negative eigenvalue and p = .5: this results in a complex eigenvalue for A^p. Then if the original matrix was real (the eigenvectors were real), the resulting matrix will be symmetric. If the original matrix was complex (the eigenvectors were complex), the resulting matrix will have no special structure.

### Also see

- [M-5] matexpsym() — Exponentiation and logarithms of symmetric matrices
- [M-5] eigensystem() — Eigenvectors and eigenvalues
- [M-4] matrix — Matrix functions

## [M-5] mean() — Means, variances, and correlations

### Syntax

```
real rowvector mean(X[, w])
real matrix variance(X[, w])
real matrix quadvariance(X[, w])
real matrix meanvariance(X[, w])
real matrix quadmeanvariance(X[, w])
real matrix correlation(X[, w])
real matrix quadcorrelation(X[, w])
```

where
X: real matrix X (rows are observations, columns are variables)
w: real colvector w and is optional

### Description

mean(X, w) returns the weighted-or-unweighted column means of data matrix X; mean() uses quad precision in forming sums and so is very accurate.
variance(X, w) returns the weighted-or-unweighted variance matrix of X. In the calculation, means are removed and those means are calculated in quad precision, but quad precision is not otherwise used.
quadvariance(X, w) returns the weighted-or-unweighted variance matrix of X. Calculation is highly accurate; quad precision is used in forming all sums.
meanvariance(X, w) returns mean(X, w)\variance(X, w).
quadmeanvariance(X, w) returns mean(X, w)\quadvariance(X, w).
correlation(X, w) returns the weighted-or-unweighted correlation matrix of X. correlation() obtains the variance matrix from variance().
quadcorrelation(X, w) returns the weighted-or-unweighted correlation matrix of X. quadcorrelation() obtains the variance matrix from quadvariance().
In all cases, w specifies the weight. Omit w, or specify w as 1 to obtain unweighted means.
In all cases, rows of X or w that contain missing values are omitted from the calculation, which amounts to casewise deletion.
