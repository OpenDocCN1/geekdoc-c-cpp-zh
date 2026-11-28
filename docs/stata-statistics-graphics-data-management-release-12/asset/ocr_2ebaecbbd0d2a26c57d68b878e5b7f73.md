+   3. The left and right eigenvectors of symmetric matrices are transposes of each other.
+   4. The eigenvectors and eigenvalues of symmetric matrices are more easily, and more accurately, computed.

For item 3. let us begin with the right-eigensystem problem:

```
AX = X * diag(L)
```

Taking the transpose of both sides results in

```
X'A = diag(L) * X'
```

because A = A' if A is symmetric (Hermitian).

symeigensystem(A, X, L) calculates right eigenvectors. To obtain the left eigenvectors, you simply transpose X.

# Normalization and order

If x is a solution to

```
Ax = λx
```

then so is cx, c 1 x 1, c ≠ 0.

The eigenvectors returned by the above routines are scaled to have length (norm) 1.

The eigenvalues are combined and returned in a vector (L) and the eigenvectors in a matrix (X). The eigenvalues are ordered from largest to smallest in absolute value (or, if the eigenvalues are complex, in length). The eigenvectors are ordered to correspond to the eigenvalues.

# Eigenvalue condition

Optional argument rcond may be specified as a value other than 0 or missing—rcond = 1 is suggested—and then rcond will be filled in with a vector containing the reciprocals of the condition numbers for the eigenvalues. Each element of rcond measures the accuracy with which the corresponding eigenvalue has been calculated: large numbers (numbers close to 1) are better and small numbers (numbers close to 0) indicate inaccuracy.

The reciprocal condition number is calculated as abs(y*x), where y: 1 x n is the left eigenvector and x n x 1 is the corresponding right eigenvector. Since y and x each have norm 1, abs(y*x) = abs(cos(theta)), where theta is the angle made by the vectors. Thus 0 <= abs(y*x) <= 1. For symmetric matrices, y*x will equal 1. It can be proved that abs(y*x) is the reciprocal of the condition number for a simple eigenvalue, and so it turns out that the sensitivity of the eigenvalue to a perturbation is a function of how far the matrix is from symmetric on this scale.

Requesting that rcond be calculated increases the amount of computation considerably.