```
>> double('abcd')
ans =
   97  98  99  100
```

To shift the characters of a string “up” in the character encoding, an integer value can be added to a string. For example, the following expression will then shift by 1:

```
>> char('abcd' + 1)
ans =
bcde
```

# PRACTICE 1.5

+   - Find the numerical equivalent of the character 't'.
+   - Find the character equivalent of 112.

# 1.6 VECTORS AND MATRICES

Vectors and matrices are used to store sets of values, all of which are the same type. A vector can be either a row vector or a column vector. A matrix can be visualized as a table of values. The dimensions of a matrix are r × c, where r is the number of rows and c is the number of columns. This is pronounced “r by c.” If a vector has n elements, a row vector would have the dimensions 1 × n, and a column vector would have the dimensions n × 1.

A scalar (one value) has the dimensions 1 × 1. Therefore, vectors and scalars are actually just special cases of matrices. Here are some diagrams showing, from left to right, a scalar, a column vector, a row vector, and a matrix.

![](bbox=[0.09, 0.65, 0.72, 0.75])

The scalar is 1 × 1, the column vector is 3 × 1 (three rows by one column), the row vector is 1 × 4 (one row by four columns), and the matrix is 2 × 3 (two rows by three columns). All of the values in these matrices are stored in what are called elements.

MATLAB is written to work with matrices; the name MATLAB is short for “matrix laboratory.” Since MATLAB is written to work with matrices, it is very easy to create vector and matrix variables, and there are many operations and functions that can be used on vectors and matrices.