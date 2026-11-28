
## References

Gould, W. W., J. S. Pitblado, and B. P. Poi. 2010. Maximum Likelihood Estimation with Stata. 4th ed. College Station, TX: Stata Press.

James, J. 2002. Remarkable Mathematicians: From Euler to von Neumann. Cambridge: Cambridge University Press.

## Also see

- [M-5] mathematical --- Important mathematical functions

## [M-5] designmatrix() — Design matrices

### Syntax

```
real matrix designmatrix(real colvector v)
```

### Description

designmatrix(v) returns a rows(v) × colmax(v) matrix with ones in the indicated columns and zero everywhere else.

### Remarks

designmatrix((1\2\3)) is equal to I(3), the 3 × 3 identity matrix.

### Conformability

```
designmatrix(v):
      v:   r × 1
result: r × colmax(v) (0 × 0 if r = 0)
```

### Diagnostics

designmatrix(v) aborts with error if any element of v is <1.

### Also see

- [M-4] standard — Functions to create standard matrices

## [M-5] det() — Determinant of matrix

### Syntax

```
numeric scalar det(numeric matrix A)
numeric scalar dettriangular(numeric matrix A)
```

### Description

det(A) returns the determinant of A.

dettriangular(A) returns the determinant of A, treating A as if it were triangular even if it is not.

### Remarks

Calculation of the determinant is made by obtaining the LU decomposition of A and then calculating the determinant of U:

```
det(A) = det(PLU)
= det(P) × det(L) × det(U)
= ±1 × 1 × det(U)
= ± det(U)
```

Since U is (upper) triangular, det(U) is simply the product of its diagonal elements. See [M-5] lud().

### Conformability

det(A), dettriangular(A):
A: n × n
result: 1 × 1

### Diagnostics

det(A) and dettriangular(A) return 1 if A is 0 × 0.

det(A) aborts with error if A is not square and returns missing if A contains missing values.

dettriangular(A) aborts with error if A is not square and returns missing if any element on the diagonal of A is missing.

Both det(A) and dettriangular(A) will return missing value if the determinant exceeds 8.99e+307.

### Also see

- [M-5] lud() — LU decomposition
- [M-4] matrix — Matrix functions

## [M-5] _diag() — Replace diagonal of a matrix

### Syntax

```
void _diag(numeric matrix Z, numeric vector v)
```

### Description

._diag(Z, v) replaces the diagonal of the matrix Z with v. Z need not be square.

- If v is a vector, the vector replaces the principal diagonal.
- If v is 1 x 1, each element of the principal diagonal is replaced with v.
- If v is a void vector (1 x 0 or 0 x 1), Z is left unchanged.

### Conformability

._diag(Z, v):
input:
Z: n x m, n <= m
v: 1 x 1, 1 x n, or n x 1
or
Z: n x m, n > m
v: 1 x 1, 1 x m, or m x 1
output:
Z: n x m

### Diagnostics

._diag(Z, v) aborts with error if Z or v is a view.

### Also see

- [M-5] diag() — Create diagonal matrix
- [M-4] manipulation — Matrix manipulation

## [M-5] diag() — Create diagonal matrix

### Syntax

numeric matrix diag(numeric matrix Z)

numeric matrix diag(numeric vector z)

### Description

diag() creates diagonal matrices.

diag(Z), Z a matrix, extracts the principal diagonal of Z to create a new matrix. Z must be square.

diag(z), z a vector, creates a new matrix with the elements of z on its diagonal.

### Remarks

Do not confuse diag() with its functional inverse, diagonal(); see [M-5] diagonal(). diag() creates a matrix from a vector (or matrix); diagonal() extracts the diagonal of a matrix into a vector.

Use of diag() should be avoided because it wastes memory. The colon operators will allow you to use vectors directly:

| Desired calculation | Equivalent |
| :--- | :--- |
| diag(v) * X. | v :* X |
| v is a column | |
| v is a row | v' :* X |
| v is a matrix | diagonal(v) :* X |
| X * diag(v) | X :* v' |
| v is a column | X :* v |
| v is a row | X :* diagonal(v)' |

In the above table, it is assumed that v is real. If v might be complex, the transpose operators that appear must be changed to transposesonly() calls, because we do not want the conjugate. For instance, v' :* X would become transposesonly(v) :* X.

### Conformability

diag(Z):
Z: m × n
result: min(m,n) × min(m,n)
diag(z):
z: 1 × n or n × 1
result: n × n

### Diagnostics

None.

### Also see

- [M-5] _diag() — Replace diagonal of a matrix
- [M-5] diagonal() — Extract diagonal into column vector
- [M-5] isdiagonal() — Whether matrix is diagonal
- [M-4] manipulation — Matrix manipulation

## [M-5] diag0cnt() — Count zeros on diagonal

### Syntax

```
real scalar diag0cnt(real matrix X)
```

### Description

diag0cnt(X) returns the number of principal diagonal elements of X that are 0.

### Remarks

diag0cnt() is often used after invsym() (see [M-5] invsym()) to count the number of columns dropped because of collinearity.

### Conformability

diag0cnt(X):
X: r x c
result: 1 x 1

### Diagnostics

diag0cnt(X) returns 0 if X is void.

### Also see

- [M-5] invsym() — Symmetric real matrix inversion
- [M-4] utility — Matrix utility functions

## [M-5] diagonal() — Extract diagonal into column vector

### Syntax

numeric colvector diagonal(numeric matrix A)

### Description

diagonal(A) extracts the diagonal of A and returns it in a column vector.

### Remarks

diagonal() may be used with nonsquare matrices.

Do not confuse diagonal() with its functional inverse, diag(); see [M-5] diag(). diagonal() extracts the diagonal of a matrix into a vector; diag() creates a diagonal matrix from a vector.

### Conformability

diagonal(A):
A: r × c
result: min(r,c) × 1

### Diagnostics

None.

### Also see

- [M-5] diag() — Create diagonal matrix
- [M-5] isdiagonal() — Whether matrix is diagonal
- [M-5] blockdiag() — Block-diagonal matrix
- [M-4] manipulation — Matrix manipulation

## [M-5] dir() — File list

### Syntax

```
string colvector dir(dirname, filetype, pattern)

string colvector dir(dirname, filetype, pattern, prefix)
```

- dirname: string scalar containing directory name
- filetype: string scalar containing "files", "dirs", or "other"
- pattern: string scalar containing match pattern
- prefix: real scalar containing 0 or 1

### Description

dir(dirname, filetype, pattern) returns a column vector containing the names of the files in dir that match pattern.

dir(dirname, filetype, pattern, prefix) does the same thing but allows you to specify whether you want a simple list of files (prefix = 0) or a list of filenames prefixed with dirname (prefix ≠ 0). dir(dirname, filetype, pattern) is equivalent to dir(dirname, filetype, pattern, 0).

pattern is interpreted by [M-5] strmatch().

### Remarks

- dir(".", "dirs", "**")
  returns a list of all directories in the current directory.

- dir(".", "files", "**")
  returns a list of all regular files in the current directory.

- dir(".", "files", "*.sthlp")
  returns a list of all *.sthlp files found in the current directory.

### Conformability

dir(dirname, filetype, pattern, prefix):
- dirname: 1 × 1
- filetype: 1 × 1
- pattern: 1 × 1
- prefix: 1 × 1 (optional)
- result: k × 1, k number of files matching pattern

### Diagnostics

dir(dirname, filetype, pattern, prefix) returns J(0,1,"") if

- no files matching pattern are found.
- directory dirname does not exist, or
- filetype is misspecified (is not equal to "files", "dirs", or "others").

dirname may be specified with or without the directory separator on the end.

dirname == "" is interpreted the same as dirname == ".", the current directory is searched.

### Also see

- [M-5] io — I/O functions

## [M-5] direxists() — Whether directory exists

### Syntax

real scalar direxists(string scalar dirname)

### Description

direxists(dirname) returns 1 if dirname contains a valid path to a directory and returns 0 otherwise.

### Conformability

direxists(dirname):
dirname: 1 × 1
result: 1 × 1

### Diagnostics

None.

### Also see

- [M-4] io — I/O functions

## [M-5] direxternal() — Obtain list of existing external globals

### Syntax

string colvector direxternal(string scalar pattern)

### Description

direxternal(pattern) returns a column vector containing the names matching pattern of the existing external globals. direxternal() returns J(0,1, "") if there are no such globals.

pattern is interpreted by [M-5] strmatch().

### Remarks

See [M-5] findexternal() for the definition of a global.

A list of all globals can be obtained by direxternal("*").

### Conformability

direxternal(pattern):
pattern: 1 x 1
result: n x 1

### Diagnostics

direxternal(pattern) returns J(0,1,"") when there are no globals matching pattern.

### Also see

- [M-5] findexternal() — Find, create, and remove external globals
- [M-4] programming — Programming functions
