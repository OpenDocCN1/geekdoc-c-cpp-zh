Solution. We begin by looking for vectors X and scalars \(\lambda\) such that \(AX = \lambda X\). If \(X = [x, y]^t\), this equality is equivalent to

```
3x + y = \lambda x
x + 3y = \lambda y
```

which is the same as

```
(3 - \lambda)x + y = 0
x + (3 - \lambda)y = 0
```

The coefficient matrix for this system is

```
C = \begin{bmatrix} 3 - \lambda & 1 \\ 1 & 3 - \lambda \end{bmatrix}
```

If C is invertible, then X = C^{-1}0 = 0. This would be a disappointing conclusion: we want nonzero X.

Thus, nonzero X can exist only when C is not invertible. This is true if and only if the determinant of C is zero—that is,

```
0 = \begin{vmatrix} 3 - \lambda & 1 \\ 1 & 3 - \lambda \end{vmatrix} = (3 - \lambda)^2 - 1 = \lambda^2 - 6\lambda + 8 = (\lambda - 2)(\lambda - 4)
```

Hence, \(\lambda = 2\) or \(\lambda = 4\).

For \(\lambda = 2\), the system in equation (5.3) becomes

```
x + y = 0
x + y = 0
```

The general solution to this system is y = [-1, -1]^t. In particular, X = [1, -1]^t is an eigenvector corresponding to \(\lambda = 2\). The reader should check that, indeed, AX = 2X.

For \(\lambda = 4\), the system (5.3) becomes

```
-x + y = 0
-x + y = 0
```

The general solution to this system is y = [1, 1]^t. In particular, Y = [1, 1]^t is an eigenvector corresponding to \(\lambda = 4\). Again, the reader should check that indeed AY = 4Y.

Finally, to finish our example, we note that

```
B = [1, 2]^t = -\frac{1}{2}[1, -1]^t + \frac{1}{2}[1, 1]^t = -\frac{1}{2}X + \frac{1}{2}Y
```