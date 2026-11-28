# [M-5] fullsvd() — Full singular value decomposition

# Syntax

```
void    fullsvd(numeric matrix A, U, s, Vt)
numeric matrix    fullsdiag(numeric colvector s, real scalar k)

void    _fullsvd(numeric matrix A, U, s, Vt)
real scalar    _svd_la(numeric matrix A, U, s, Vt)
```

# Description

fullsvd(A, U, s, Vt) calculates the singular value decomposition of m × n matrix A, returning the result in U, s, and Vt. Singular values in s are sorted from largest to smallest.

fullsdiag(s, k) converts column vector s returned by fullsvd() into matrix S. In all cases, the appropriate call for this function is
S = fullsdiag(s, rows(A)-cols(A))

fullsvd(A, U, s, Vt) does the same as fullsvd(), except that, in the process, it destroys A. Use of fullsvd() in place of fullsvd() conserves memory.

._svd_la() is the interface into the [M-1] LAPACK SVD routines and is used in the implementation of the previous functions. There is no reason you should want to use it. _svd_la() is similar to fullsvd(). It differs in that it returns a real scalar equal to 1 if the numerical routines fail to converge, and it returns 0 otherwise. The previous SVD routines set s to contain missing values in this unlikely case.

# Remarks

Remarks are presented under the following headings:

+   - Introduction
+   - Relationship between the full and thin SVDs
+   - The contents of s
+   - Possibility of convergence problems

Documented here is the full SVD, appropriate in all cases, but of interest mainly when A: m × n, m < n. There is a thin SVD that conserves memory when m ≥ n; see [M-5] svd(). The relationship between the two is discussed in Relationship between the full and thin SVDs below.

# Introduction

The SVD is used to compute accurate solutions to linear systems and least-squares problems, to compute the 2-norm, and to determine the numerical rank of a matrix.