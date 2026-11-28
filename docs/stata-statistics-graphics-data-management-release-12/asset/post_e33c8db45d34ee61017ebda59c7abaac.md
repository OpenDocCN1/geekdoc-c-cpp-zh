
## Diagnostics

None.

## Also see

- [M-4] manipulation — Matrix manipulation

## [M-5] _substr() — Substitute into string

### Syntax

```
void _substr(string scalar s, string scalar tosub, real scalar pos)
```

### Description

_substr(s, tosub, pos) substitutes tosub into s at position pos. The first position of s is pos = 1. _substr() may be used with text or binary strings.
Do not confuse _substr() with substr(), which extracts substrings; see [M-5] substr().

### Remarks

If s contains "abcdef", then _substr(s, "XY", 2) changes s to contain "aXYdef".

### Conformability

| | input | output |
|---|---|---|
| s | 1 × 1 | 1 × 1 |
| tosub | 1 × 1 | |
| pos | 1 × 1 | |

### Diagnostics

_substr(s, tosub, pos) does nothing if tosub=="".
_substr(s, tosub, pos) may not be used to extend s: _substr() aborts with error if substituting tosub into s would result in a string longer than the original s. _substr() also aborts with error if pos ≤ 0 or pos ≥ . unless tosub is "".
_substr(s, tosub, pos) aborts with error if s or tosub are views.

### Also see

- [M-4] string — String manipulation functions

## [M-5] substr() — Extract substring

### Syntax

string matrix substr(string matrix s, real matrix b, real matrix l)
string matrix substr(string matrix s, real matrix b)

### Description

substr(s, b, l) returns the substring of s starting at position b and continuing for a length of l.

where

- 1. b specifies the starting position; the first character of the string is b = 1.
- 2. b > 0 is interpreted as distance from the start of the string; b = 2 means starting at the second character.
- 3. b < 0 is interpreted as distance from the end of string; b = -1 means starting at the last character; b = -2 means starting at the second from last character.
- 4. l specifies the length; l = 2 means for two characters.
- 5. l < 0 is treated the same as l = 0; no characters are copied.
- 6. l >= . is interpreted to mean to the end of the string.

substr(s, b) is equivalent to substr(s, b, .) for strings that do not contain binary 0. If there is a binary 0 to the right of the position from which b is to start, the substring from b up to but not including the binary 0 is returned.

When arguments are not scalar, substr() returns element-by-element results.

### Conformability

| Function | s | b | l | result | Conformability |
|---|---|---|---|---|---|
| substr(s, b, l) | r1 × c1 | r2 × c2 | r3 × c3 | max(r1, r2, r3) × max(c1, c2, c3) | s, b, and l conformable |
| substr(s, b) | r1 × c1 | r2 × c2 | | max(r1, r2) × max(c1, c2) | s and b conformable |

### Diagnostics

In substr(s, b, l) and substr(s, b), if b describes a position before the beginning of the string or after the end, "" is returned. If b + l describes a position to the right of the end of the string, results are as if a smaller value for l were specified.

### Also see

- [M-4] string — String manipulation functions

## [M-5] sum() — Sums

### Syntax

```
numeric colvector    rowsum(numeric matrix Z [, missing])
numeric rowvector    colsum(numeric matrix Z [, missing])
numeric scalar       sum(numeric matrix Z [, missing])

numeric colvector    quadrowsum(numeric matrix Z [, missing])
numeric rowvector    quadcolsum(numeric matrix Z [, missing])
numeric scalar       quadsum(numeric matrix Z [, missing])
```

where optional argument missing is a real scalar that determines how missing values in Z are treated:

- 1. Specifying missing as 0 is equivalent to not specifying the argument; missing values in Z are treated as contributing 0 to the sum.
- 2. Specifying missing as 1 (or nonzero) specifies that missing values in Z are to be treated as missing values and to turn the sum to missing.

### Description

rowsum(Z) and rowsum(Z, missing) return a column vector containing the sum over the rows of Z.

colsum(Z) and colsum(Z, missing) return a row vector containing the sum over the columns of Z.

sum(Z) and sum(Z, missing) return a scalar containing the sum over the rows and columns of Z.

quadrowsum(), quadcolsum(), and quadsum() are quad-precision variants of the above functions. The sum is accumulated in quad precision and then rounded to double precision and returned.

Argument missing determines how missing values are treated. If missing is not specified, results are the same as if missing = 0 were specified; missing values are treated as zero. If missing = 1 is specified, missing values are treated as missing values.

These functions may be used with real or complex matrix Z.

### Remarks

All functions return the same type as the argument. real if argument is real, complex if complex.

### Conformability

| Function | Z | missing | result |
|---|---|---|---|
| rowsum(Z, missing), quadrowsum(Z, missing) | r × c | 1 × 1 (optional) | 1 × 1 |
| colsum(Z, missing), quadcolsum(Z, missing) | r × c | 1 × 1 (optional) | 1 × 1 |
| sum(Z, missing), quadsum(Z, missing) | r × c | 1 × 1 (optional) | 1 × 1 |

### Diagnostics

If missing = 0, missing values are treated as contributing zero to the sum; they do not turn the sum to missing. Otherwise, missing values turn the sum to missing.

### Also see

- [M-5] mean() — Means, variances, and correlations
- [M-5] runningsum() — Running sum of vector
- [M-5] cross() — Cross products
- [M-4] mathematical — Important mathematical functions
- [M-4] utility — Matrix utility functions

## [M-5] svd() — Singular value decomposition

### Syntax

```
void svd(numeric matrix A, U, s, Vt)
real colvector svdsvd(numeric matrix A)
void _svd(numeric matrix A, s, Vt)
real colvector _svdsvd(numeric matrix A)
real scalar _svd_la(numeric matrix A, s, Vt)
```

### Description

svd(A, U, s, Vt) calculates the singular value decomposition of A: m × n, m ≥ n, returning the result in U, s, and Vt. Singular values returned in s are sorted from largest to smallest.
svdsvd(A) returns the singular values of A: m × n, m ≥ n or m < n (that is, no restriction), in a column vector of length min(m,n). U and Vt are not calculated.
_svd(A, s, Vt) does the same as svd(), except that it returns U in A. Use of _svd() conserves memory.
_svdsvd(A) does the same as svdsvd(), except that, in the process, it destroys A. Use of _svdsvd() conserves memory.
_svd_la() is the interface into the [M-1] LAPACK SVD routines and is used in the implementation of the previous functions. There is no reason you should want to use it.

### Remarks

Remarks are presented under the following headings:
Introduction
Possibility of convergence problems
Documented here is the thin svd, appropriate for use with A: m × n, m ≥ n. See [M-5] fullsvd() for the full SVD, appropriate for use in all cases. The relationship between the two is discussed in Relationship between the full and thin SVDs in [M-5] fullsvd().
Use of the thin SVD—the functions documented here—is preferred when m ≥ n.

### Introduction

The SVD is used to compute accurate solutions to linear systems and least-squares problems, to compute the 2-norm, and to determine the numerical rank of a matrix.

The singular value decomposition (SVD) of $A: m \times n, m \ge n$, is given by

$A = U * \text{diag}(s) * V'$

where:
U: m x n and U'U = I(n)
s: n x 1
V: n x n and orthogonal (unitary)

When A is complex, the transpose operator ' is understood to mean the conjugate transpose operator.

Vector s contains the singular values, and those values are real even when A is complex. s is ordered so that the largest singular value appears first, then the next largest, and so on.

Function svd(A, U, s, Vt) returns U, s, and Vt = V'.

Function svdsvd(A) returns s, omitting the calculation of U and Vt. Also, whereas svd() is suitable for use only in the case m >= n, svdsvd() may be used in all cases.

### Possibility of convergence problems

It is possible, although exceedingly unlikely, that the SVD routines could fail to converge. svd(), svdsvd(), _svd(), and _svdsvd() then return singular values in s equal to missing.

In coding, it is perfectly acceptable to ignore this possibility because (1) it is so unlikely and (2) even if the unlikely event occurs, the missing values will properly reflect the situation. If you do wish to check, in addition to checking missing(s)>0 (see [M-5] missing()), you must also check missing(A)==0 because that is the other reason s could contain missing values. Convergence was not achieved if missing(s) > 0 & missing(A)==0. If you are calling one of the destructive-of-A versions of SVD, remember to check missing(A)==0 before extracting singular values.

### Conformability

| | input | output |
|---|---|---|
| A | m × n, m ≥ n | |
| U | | m × n |
| s | | n × 1 |
| Vt | | n × n |
