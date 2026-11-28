# symeigensystem(A, X, L):

input:
    A:   n x n
output:
    X:   n x n      (columns contain eigenvectors)
    L:   1 x n
    result: void

# symeigenvalues(A):

input:
    A:   n x n
output:
    result:   1 x n      (contains eigenvalues)

# _eigensystem(A, X, L, rcond, nobalance):

input:
    A:   n x n
    rcond:   1 x 1      (optional, specify as 1 to obtain rcond)
    nobalance:   1 x 1      (optional, specify as 1 to prevent balancing)
output:
    A:   0 x 0
    X:   n x n      (columns contain eigenvectors)
    L:   1 x n
    rcond:   1 x n      (optional)
    result:   void

# _left eigensystem(A, X, L, rcond, nobalance):

input:
    A:   n x n
    rcond:   1 x 1      (optional, specify as 1 to obtain rcond)
    nobalance:   1 x 1      (optional, specify as 1 to prevent balancing)
output:
    A:   0 x 0
    X:   n x n      (rows contain eigenvectors)
    L:   n x 1
    rcond:   1 x 1      (optional)
    result:   void

# _eigenvalues(A, rcond, nobalance):

input:
    A:   n x n
    rcond:   1 x 1      (optional, specify as 1 to obtain rcond)
    nobalance:   1 x 1      (optional, specify as 1 to prevent balancing)
output:
    A:   0 x 0
    rcond:   1 x n      (optional)
    result:   1 x n      (contains eigenvalues)