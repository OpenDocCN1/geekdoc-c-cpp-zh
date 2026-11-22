The real power of MATLAB is illustrated in its ability to carry out matrix calculations. The inner product of two vectors (dot product) can be calculated using the * operator,

```
a * b
```

and likewise, the outer product

```
b * a
```

To illustrate vector-matrix multiplication, first redefine a and b,

```
a = [ 1 2 3 ]
```

and

```
b = [ 4 5 6 ]'
```

Now, try

```
a * A
```

or

```
A * b
```

What happens when the dimensions are not those required by the operations? Try

```
A * a
```

Matrix-matrix multiplication is carried out in like wise fashion:

```
A * A
```

Mixed operations with scalars are also possible:

```
A / pi
```

It is important to always remember that MATLAB will apply the simple arithmetic operators in vector-matrix fashion if possible. At times, you will want to carry out calculations item-by-item in a matrix or vector. MATLAB provides for that too. For example,

```
A ^ 2
```

results in matrix multiplication of A with itself. What if you want to square each element of A? That can be done with

```
A .^ 2
```

The . preceding the ^ operator signifies that the operation is to be carried out item-by-item. The MATLAB manual calls these _array operations_.

When the division operator (/) is used with matrices, the use of a matrix inverse is implied. Therefore, if A is a square, nonsingular matrix, then B/A corresponds to the right multiplication of B by the inverse of A. A longer way to do this used the `inv` function, that is, B*inv(A) ; however, using the division operator is more efficient since X = B/A is actually solved as the set of equations X*A=B using a decomposition/elimination scheme.

The "left division" operator ( \\, the backslash character) is used in matrix operations also. As above, A\\B corresponds to the left multiplication of B by the inverse