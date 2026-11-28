# Diagnostics

cholsolve(A, B, ...) and _cholsolve(A, B, ...) return a result of all missing values if A is not positive definite or if A contains missing values.

_cholsolve(A, B, ...) also aborts with error if A or B is a view.

All functions use the elements from the lower triangle of A without checking whether A is symmetric or, in the complex case, Hermitian.

# Also see

+   [M-5] cholesky() — Cholesky square-root decomposition
+   [M-5] cholinv() — Symmetric, positive-definite matrix inversion
+   [M-5] solveupper() — Solve AX=B for X, A triangular
+   [M-5] lusolve() — Solve AX=B for X using LU decomposition
+   [M-5] qrsolve() — Solve AX=B for X using QR decomposition
+   [M-5] svsolve() — Solve AX=B for X using singular value decomposition
+   [M-5] solve_tol() — Tolerance used by solvers and inverters
+   [M-4] matrix — Matrix functions
+   [M-4] solvers — Functions to solve AX=B and to obtain A inverse