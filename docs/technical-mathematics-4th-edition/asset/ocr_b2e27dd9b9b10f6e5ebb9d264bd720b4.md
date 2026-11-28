# EXAMPLE 19.3

The matrix 
 [ 2 1 ] 
 [ 5 7 ] 
 is a square matrix of order 2 and the matrix 
 [ 5 -7 8 ] 
 [ 2 -1 0 ] 
 [ 0 3 5 ] 
 is a square matrix of order 3.

A double-subscript notation has been developed to allow us to refer to specific elements. The first numeral in the subscripts refers to the row in which the element lies and the second numeral refers to the column. An example of this notation is matrix A.

```
A = [ a11 a12 a13 a14 ]
    [ a21 a22 a23 a24 ]
    [ a31 a32 a33 a34 ]
    [ a41 a42 a43 a44 ]
```

The elements a11, a22, a33, a44 are the main diagonal of this square matrix of order 4.

# COEFFICIENT MATRIX

When working with a system of linear equations, a coefficient matrix can be formed from the coefficients of the equations. For example, the system

```
{ 2x + 3y - 5z = 8
  4x - 7y + 22z = 15 }
```

has the coefficient matrix

```
[ 2  3 -5 ]
[ 4 -7 22 ]
```

# AUGMENTED MATRIX

If the column vector formed by the constants to the right of the equal symbols, [ 8 ]
[ 15 ], is adjoined to the right of the coefficient matrix, we get a new matrix called the augmented matrix of the system of linear equations. For example, for the system used previously,

```
{ 2x + 3y - 5z = 8
  4x - 7y + 22z = 15 }
```