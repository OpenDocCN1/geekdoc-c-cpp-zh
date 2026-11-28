# # symeigensystem() and symeigenvalues()

+   1. Use L = symeigenvalues(A) and symeigensystem(A, X, L) for symmetric or Hermitian matrices A.
+   2. Use L = symeigenvalues(A) when you do not need the eigenvectors; it will save both time and memory.
+   3. The eigenvalues returned by L = symeigenvalues(A) and by symeigensystem(A, X, L) are of storage type real. Eigenvalues of symmetric and Hermitian matrices are always real.
+   4. The eigenvectors returned by symeigensystem(A, X, L) are of storage type real when A is of storage type real and of storage type complex when A is of storage type complex.
+   5. If you are using symeigensystem(A, X, L) interactively (outside a program), X and L must be predefined. Type : symeigensystem(A, X=., L=.)

# ## Conformability

eigensystem(A, X, L, rcond, nobalance):

| input: | | |
|---|---|---|
| A: | n x n | |
| rcond: | 1 x 1 | (optional, specify as 1 to obtain rcond) |
| nobalance: | 1 x 1 | (optional, specify as 1 to prevent balancing) |
| output: | | |
| X: | n x n | (columns contain eigenvectors) |
| L: | 1 x n | |
| rcond: | 1 x n | (optional) |
| result: | void | |

left eigensystem(A, X, L, rcond, nobalance):

| input: | | |
|---|---|---|
| A: | n x n | |
| rcond: | 1 x 1 | (optional, specify as 1 to obtain rcond) |
| nobalance: | 1 x 1 | (optional, specify as 1 to prevent balancing) |
| output: | | |
| X: | n x n | (rows contain eigenvectors) |
| L: | 1 x n | |
| rcond: | n x 1 | (optional) |
| result: | void | |

eigenvalues(A, rcond, nobalance):

| input: | | |
|---|---|---|
| A: | n x n | |
| rcond: | 1 x 1 | (optional, specify as 1 to obtain rcond) |
| nobalance: | 1 x 1 | (optional, specify as 1 to prevent balancing) |
| output: | | |
| rcond: | 1 x n | (optional) |
| result: | 1 x n | (contains eigenvalues) |