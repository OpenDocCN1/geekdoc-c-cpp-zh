As in the previous example, we have reduced the problem to solving a system of homogeneous equations. If we can show that the linear system has infinitely many solutions, then the original polynomials must be linearly dependent.

Since the coefficient matrix is square, we can once again look at its determinant. If the determinant is zero, by Theorem 3.7, the system has infinitely many solutions:

```
| 1  2  0 |                         | 1  2  0 |
| 1  1  1 |  -R1+R2  ->           | 0 -1  1 |
| 0 -1  1 |                         | 0 -1  1 |
                                      = 0 (two identical rows).
```

As in the previous example, we point out a shortcut method. One can immediately form an augmented matrix for a homogeneous system where the columns on the left are the coefficients of each polynomial:

```
1  [ 1  2  0 | 0 ]
x  [ 1  1  1 | 0 ]
x^2[ 0 -1  1 | 0 ] .
```

The notation to the left of the matrix keeps track of the coefficients of the polynomial, for the order in which they are inserted into each column must be consistent.

# Example 3.26 We show that the following matrices are linearly independent in M22:

```
[ 1 1 ]   [ 1 1 ]   [ 1 0 ]
[ 0 1 ] , [ 1 0 ] , [ 1 1 ] .
```

For suppose

```
a [ 1 1 ] + b [ 1 1 ] + c [ 1 0 ] = [ 0 0 ]
  [ 0 1 ]   [ 1 0 ]   [ 1 1 ]   [ 0 0 ]
```

Then combining the righthand side we have

```
[ a+b+c  a+b ] = [ 0 0 ]
[ b+c    a+c ]   [ 0 0 ]
```

Equating, yields again a homogeneous system of equations:

```
{ a+b+c = 0
  { a+b   = 0
  { b+c   = 0
  { a+c   = 0
```