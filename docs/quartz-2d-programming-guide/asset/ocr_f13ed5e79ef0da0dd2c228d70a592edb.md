This matrix describes a rotation operation, rotating the point (x, y) counterclockwise by an angle a:

```
[ cos a  sin a  0 ]
[ -sin a cos a  0 ]
[ 0      0      1 ]
```

These are the resulting equations that Quartz uses to apply the rotation:

```
x' = x cos a - y sin a
y' = x sin a + y cos a
```

This equation concatenates a rotation operation with a translation operation:

```
[ cos a  sin a  0 ]   [ cos a  sin a  0 ]   [ 1 0 0 ]
[ -sin a cos a  0 ] = [ -sin a cos a  0 ] x [ 0 1 0 ]
[ tx     ty     1 ]   [ 0      0      1 ]   [ tx ty 1 ]
```

These are the resulting equations that Quartz uses to apply the transform:

```
x' = x cos a - y sin a + tx
y' = x sin a + y cos a + ty
```

Note that the order in which you concatenate matrices is important—matrix multiplication is not commutative. That is, the result of multiplying matrix A by matrix B does not necessarily equal the result of multiplying matrix B by matrix A.

As previously mentioned, concatenation is the reason the affine transformation matrix contains a third column with the constant values 0 0, 1. To multiply one matrix against another matrix, the number of columns of one matrix must match the number of rows of the other. This means that a 2 x 3 matrix cannot be multiplied against a 2 x 3 matrix. Thus we need the extra column containing the constant values.

An inversion operation produces original coordinates from transformed ones. Given the coordinates (x, y), which have been transformed by a given matrix A to new coordinates (x', y'), transforming the coordinates (x', y') by the inverse of matrix A produces the original coordinates (x, y). When a matrix is multiplied by its inverse, the result is the identity matrix.