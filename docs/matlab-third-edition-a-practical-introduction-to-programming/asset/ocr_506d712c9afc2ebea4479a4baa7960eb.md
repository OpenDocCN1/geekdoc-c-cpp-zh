Performing this matrix multiplication for each row results in:

```
a'11 x1 + a'12 x2 = b'1
a'22 x2 = b'2
```

So, the solution is:

```
x2 = b'2 / a'22
x1 = (b'1 - a'12 x2) / a'11
```

Similarly, for a 3 x 3 system, the augmented matrix is reduced to upper triangular form:

```
[ a11 a12 a13 b1 ] -> [ a'11 a'12 a'13 b'1 ]
[ a21 a22 a23 b2 ]   [ 0   a'22 a'23 b'2 ]
[ a31 a32 a33 b3 ]   [ 0   0    a'33 b'3 ]
```

(This will be done systematically by first getting a 0 in the a21 position, then a31, and, finally, a32). Then, the solution will be:

```
x3 = b'3 / a'33'
x2 = (b'2 - a'23 x3) / a'22
x1 = (b'1 - a'13 x3 - a'12 x2) / a'11
```

Note that we find the last unknown, x3, first, then the second unknown, and then the first unknown. This is why it is called back substitution.

As an example, consider the following 2 x 2 system of equations:

```
x1 + 2x2 = 2
2x1 + 2x2 = 6
```

As a matrix equation Ax = b, this is:

```
[ 1 2 ] [ x1 ] = [ 2 ]
[ 2 2 ] [ x2 ]   [ 6 ]
```

The first step is to augment the coefficient matrix A with b to get an augmented matrix [A|b]:

```
[ 1 2 2 ]
[ 2 2 6 ]
```

For forward elimination, we want to get a 0 in the a21 position. To accomplish this, we can modify the second line in the matrix by subtracting from it 2 * the first row.