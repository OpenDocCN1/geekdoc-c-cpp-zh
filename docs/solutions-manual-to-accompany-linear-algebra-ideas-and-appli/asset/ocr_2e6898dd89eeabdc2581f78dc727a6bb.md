Let us demonstrate these comments with another example.

# EXAMPLE 5.3

Find all eigenvalues and a basis for the corresponding eigenspace for the matrix

```
A = [ 3  1  0 ]
    [ 0  1  0 ]
    [ 4  2  1 ]
```

Use your answer to compute \( A^{100}B \), where \( B = [2, 2, 8]^T \).

Solution. We compute

```
A - \lambda I = [ 3  1  0 ] - \lambda [ 1  0  0 ] = [ 3 - \lambda   1       0   ]
                 [ 0  1  0 ]   [ 0  1  0 ]   [ 0      1 - \lambda  0   ]
                 [ 4  2  1 ]   [ 0  0  1 ]   [ 4       2      1 - \lambda ]
```

Then

```
det(A - \lambda I) = | 3 - \lambda   1       0   |
                      | 0      1 - \lambda  0   | = -\lambda^3 + 5\lambda^2 - 7\lambda + 3 = -(\lambda - 1)^2(\lambda - 3)
                      | 4       2      1 - \lambda |
```

(One could, for example, do a Laplace expansion along the first row.)

The roots are \(\lambda = 1\) and \(\lambda = 3\). These are the eigenvalues.

To find the eigenvectors, let us first consider the \(\lambda = 1\) case. The equation \((A - I)X = 0\) says

```
[ 2  1  0 ] [ x1 ]   [ 0 ]
[ 0  0  0 ] [ x2 ] = [ 0 ]
[ 4  2  0 ] [ x3 ]   [ 0 ]
```

By inspection, this is a rank 1 system. Hence, we have a two-dimensional solution set. The reduced form of the augmented matrix is

```
[ 2  1  0  0 ]
[ 0  0  0  0 ]
[ 0  0  0  0 ]
```

The pivot variable is \(x_1\), while \(x_2\) and \(x_3\) are free. Also, \(x_1 = -x_2/2\). We set \(x_2 = 2s\) (to avoid fractions) and \(x_3 = t\), finding

```
X = [ -2s/2 ]^T = s[-1, 2, 0]^T + t[0, 0, 1]^T
    [  2s   ]
    [   t   ]
```

A basis for the \(\lambda = 1\) eigenspace is \(X_1 = [-1, 2, 0]^T\) and \(X_2 = [0, 0, 1]^T\).