The above is interpreted to mean

```
x1 = x1
x2 = -x1 + x3
x3 = x3
```

ignoring roundoff error.

# Conformability

```
invsym(A), invsym(A, order):
    A: n x n
    order: 1 x k or k x 1, k <= n (optional)
    result: n x n
_invsym(A), _invsym(A, order):
    A: n x n
    order: 1 x k or k x 1, k <= n (optional)
    output: A: n x n
```

# Diagnostics

invsym(A), invsym(A, order), _invsym(A), and _invsym(A, order) assume that A is symmetric; they do not check. If A is nonsymmetric, they treat it as if it were symmetric and equal to its upper triangle.

invsym() and _invsym() return a result containing missing values if A contains missing values.

_invsym() aborts with error if A is a view. Both functions abort with argument-out-of-range error if order is specified and contains values less than 1, greater than rows(A), or the same value more than once.

invsym() and _invsym() return a matrix of zeros if A is not positive definite.

# Also see

+   [M-5] cholinv() — Symmetric, positive-definite matrix inversion
+   [M-5] luinv() — Square matrix inversion
+   [M-5] qrinv() — Generalized inverse of matrix via QR decomposition
+   [M-5] pinv() — Moore-Penrose pseudoinverse
+   [M-5] diag0cnt() — Count zeros on diagonal
+   [M-4] matrix — Matrix functions
+   [M-4] solvers — Functions to solve AX=B and to obtain A inverse