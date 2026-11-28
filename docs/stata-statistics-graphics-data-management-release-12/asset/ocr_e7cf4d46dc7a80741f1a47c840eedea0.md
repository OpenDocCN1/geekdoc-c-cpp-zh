# Introduction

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

Function svdsv(A) returns s, omitting the calculation of U and Vt. Also, whereas svd() is suitable for use only in the case m >= n, svdsv() may be used in all cases.

# Possibility of convergence problems

It is possible, although exceedingly unlikely, that the SVD routines could fail to converge. svd(), svdsv(), .svd(), and _svdsv() then return singular values in s equal to missing.

In coding, it is perfectly acceptable to ignore this possibility because (1) it is so unlikely and (2) even if the unlikely event occurs, the missing values will properly reflect the situation. If you do wish to check, in addition to checking missing(s)>0 (see [M-5] missing()), you must also check missing(A)==0 because that is the other reason s could contain missing values. Convergence was not achieved if missing(s) > 0 & missing(A)==0. If you are calling one of the destructive-of-A versions of SVD, remember to check missing(A)==0 before extracting singular values.

# Conformability

```
svd(A, U, s, Vt):
  input:
    A: m x n, m >= n
  output:
    U: m x n
    s: n x 1
    Vt: n x n
```