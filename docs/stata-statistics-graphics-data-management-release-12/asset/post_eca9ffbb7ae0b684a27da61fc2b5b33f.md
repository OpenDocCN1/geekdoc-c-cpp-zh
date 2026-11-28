
## Balancing

By default, balancing is performed for general matrices. Optional argument `nobalance` allows you to suppress balancing.

Balancing is related to row-and-column equilibration; see [M-5] `equilrc()`. Here, however, a diagonal matrix \( D \) is found such that \( DAD^{-1} \) is better balanced; the eigenvectors and eigenvalues for \( DAD^{-1} \) are extracted, and then the eigenvectors and eigenvalues are adjusted by \( D \) so that they reflect those for the original \( A \) matrix.

There is no gain from these machinations when \( A \) is symmetric, so the symmetric routines do not have a `nobalance` argument.

## eigensystem() and eigenvalues()

- 1. Use \( L = \text{eigenvalues}(A) \) and \(\text{eigensystem}(A, X, L)\) for general matrices \( A \).
- 2. Use \( L = \text{eigenvalues}(A) \) when you do not need the eigenvectors; it will save both time and memory.
- 3. The eigenvalues returned by \( L = \text{eigenvalues}(A) \) and by \(\text{eigensystem}(A, X, L)\) are of storage type complex even if the eigenvalues are real (that is, even if \(\text{Im}(L)==0\)). If the eigenvalues are known to be real, you can save computer memory by subsequently coding

```
L = Re(L)
```

If you wish to test whether the eigenvalues are real, examine `mreldifre(L)`; see [M-5] `reldif()`.
- 4. The eigenvectors returned by \(\text{eigensystem}(A, X, L)\) are of storage type complex even if the eigenvectors are real (that is, even if \(\text{Im}(X)==0\)). If the eigenvectors are known to be real, you can save computer memory by subsequently coding

```
X = Re(X)
```

If you wish to test whether the eigenvectors are real, examine `mreldifre(X)`; see [M-5] `reldif()`.
- 5. If you are using \(\text{eigensystem}(A, X, L)\) interactively (outside a program), \( X \) and \( L \) must be predefined. Type

```
: eigensystem(A, X*, L*, .)
```

## lfteigensystem()

What was just said about \(\text{eigensystem}()\) applies equally well to \(\text{lfteigensystem}()\).

If you need only the eigenvalues, use \( L = \text{eigenvalues}(A) \). The eigenvalues are the same for both left and right systems.

## symeigensystem() and symeigenvalues()

- 1. Use L = symeigenvalues(A) and symeigensystem(A, X, L) for symmetric or Hermitian matrices A.
- 2. Use L = symeigenvalues(A) when you do not need the eigenvectors; it will save both time and memory.
- 3. The eigenvalues returned by L = symeigenvalues(A) and by symeigensystem(A, X, L) are of storage type real. Eigenvalues of symmetric and Hermitian matrices are always real.
- 4. The eigenvectors returned by symeigensystem(A, X, L) are of storage type real when A is of storage type real and of storage type complex when A is of storage type complex.
- 5. If you are using symeigensystem(A, X, L) interactively (outside a program), X and L must be predefined. Type: symeigensystem(A, X=., L=.)

## Conformability

eigensystem(A, X, L, rcond, nobalance):

| input | | |
|---|---|---|
| A | n x n | |
| rcond | 1 x 1 | (optional, specify as 1 to obtain rcond) |
| nobalance | 1 x 1 | (optional, specify as 1 to prevent balancing) |
| output | | |
| X | n x n | (columns contain eigenvectors) |
| L | 1 x n | |
| rcond | 1 x n | (optional) |
| result | void | |

left eigensystem(A, X, L, rcond, nobalance):

| input | | |
|---|---|---|
| A | n x n | |
| rcond | 1 x 1 | (optional, specify as 1 to obtain rcond) |
| nobalance | 1 x 1 | (optional, specify as 1 to prevent balancing) |
| output | | |
| X | n x n | (rows contain eigenvectors) |
| L | 1 x n | |
| rcond | n x 1 | (optional) |
| result | void | |

eigenvalues(A, rcond, nobalance):

| input | | |
|---|---|---|
| A | n x n | |
| rcond | 1 x 1 | (optional, specify as 1 to obtain rcond) |
| nobalance | 1 x 1 | (optional, specify as 1 to prevent balancing) |
| output | | |
| rcond | 1 x n | (optional) |
| result | 1 x n | (contains eigenvalues) |

### symeigensystem(A, X, L):

input:
A: n x n

output:
X: n x n (columns contain eigenvectors)
L: 1 x n
result: void

### symeigenvalues(A):

input:
A: n x n

output:
result: 1 x n (contains eigenvalues)

### _eigensystem(A, X, L, rcond, nobalance):

input:
A: n x n
rcond: 1 x 1 (optional, specify as 1 to obtain rcond)
nobalance: 1 x 1 (optional, specify as 1 to prevent balancing)

output:
A: 0 x 0
X: n x n (columns contain eigenvectors)
L: 1 x n
rcond: 1 x n (optional)
result: void

### _left eigensystem(A, X, L, rcond, nobalance):

input:
A: n x n
rcond: 1 x 1 (optional, specify as 1 to obtain rcond)
nobalance: 1 x 1 (optional, specify as 1 to prevent balancing)

output:
A: 0 x 0
X: n x n (rows contain eigenvectors)
L: n x 1
rcond: 1 x 1 (optional)
result: void

### _eigenvalues(A, rcond, nobalance):

input:
A: n x n
rcond: 1 x 1 (optional, specify as 1 to obtain rcond)
nobalance: 1 x 1 (optional, specify as 1 to prevent balancing)

output:
A: 0 x 0
rcond: 1 x n (optional)
result: 1 x n (contains eigenvalues)

### _symeigensystem(A, X, L):

input:
A: n x n

output:
A: 0 x 0
X: n x n (columns contain eigenvectors)
L: 1 x n
result: void

### _symeigenvalues(A):

input:
A: n x n

output:
A: 0 x 0
result: 1 x n (contains eigenvalues)

### _eigen_la(todo, A, X, L, rcond, nobalance):

input:
todo: 1 x 1
A: n x n
rcond: 1 x 1
nobalance: 1 x 1

output:
A: 0 x 0
X: n x n
L: 1 x n or n x 1
rcond: 1 x n or n x 1 (optional)
result: 1 x 1 (return code)

### _symeigen_la(todo, A, X, L):

input:
todo: 1 x 1
A: n x n

output:
A: 0 x 0
X: n x n
L: 1 x n
result: 1 x 1 (return code)

## Diagnostics

All functions return missing-value results if A has missing values.
symeigensystem(), symeigenvalues(), _symeigensystem(), and _symeigenvalues() use the lower triangle of A without checking for symmetry. When A is complex, only the real part of the diagonal is used.

## References

Gould, W. W. 2011a. Understanding matrices intuitively, part 1. The Stata Blog: Not Elsewhere Classified.
http://blog.stata.com/2011/03/03/understanding-matrices-intuitively-part-1/

— 2011b. Understanding matrices intuitively, part 2: eigenvalues and eigenvectors. The Stata Blog: Not Elsewhere Classified. http://blog.stata.com/2011/03/09/understanding-matrices-intuitively-part-2/

## Also see

- [M-5] matiexpsym() — Exponentiation and logarithms of symmetric matrices
- [M-5] matpowersym() — Powers of a symmetric matrix
- [M-4] matrix — Matrix functions

## [M-5] eigensystemselect() — Compute selected eigenvectors and eigenvalues

### Syntax

```
void eigensystemselectr(A, range, X, L)
void lefteigensystemselectr(A, range, X, L)
void eigensystemselecti(A, index, X, L)
void lefteigensystemselecti(A, index, X, L)
void eigensystemselectf(A, f, X, L)
void lefteigensystemselectf(A, f, X, L)
symeigensystemselectr(A, range, X, L)
symeigensystemselecti(A, index, X, L)
```

- A: numeric matrix
- range: real vector (range of eigenvalues to be selected)
- index: real vector (indices of eigenvalues to be selected)
- f: pointer scalar (points to a function used to select eigenvalue)

- X: numeric matrix of eigenvectors
- L: numeric vector of eigenvalues

The following routines are used in implementing the above routines:

```
void _eigenselectr_la(numeric matrix A, XL, XR, L,
string scalar side, real vector index)
void _eigenselectr_la(numeric matrix A, XL, XR, L,
string scalar side, real vector range)
void _eigenselectf_la(numeric matrix A, XL, XR, L,
string scalar side, pointer scalar f)
real scalar _eigenselect_la(numeric matrix A, XL, XR, L, select,
string scalar side, real scalar nf0lopin)
real scalar _symeigenselect_la(numeric matrix A, X, L, ifail,
real scalar type, lower, upper, abstol)
```

### Description

eigensystemselectr(A, range, X, L) computes selected right eigenvectors of a square, numeric matrix A along with their corresponding eigenvalues. Only the eigenvectors corresponding to selected eigenvalues are computed. Eigenvalues that lie in a range are selected. The selected eigenvectors are returned in X, and their corresponding eigenvalues are returned in L.
