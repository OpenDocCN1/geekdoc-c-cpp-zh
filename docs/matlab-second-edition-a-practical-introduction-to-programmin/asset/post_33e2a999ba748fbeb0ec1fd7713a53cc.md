
```
mat =
  3   5   7
  9  33  11
```

```
>> numel(mat)
ans =
   6
```

For vectors, this is equivalent to the length of the vector. For matrices, it is the product of the number of rows and columns.

MATLAB also has a built-in expression `end` that can be used to refer to the last element in a vector; for example, `v(end)` is equivalent to `v(length(v))`. For matrices, it can refer to the last row or column. So, for example, using `end` for the row index would refer to the last row.

In this case, the element referred to is in the first column of the last row:

```
>> mat = [1:3; 4:6]'
mat =
   1   4
   2   5
   3   6
```

```
>> mat(end,1)
ans =
   3
```

Using `end` for the column index would refer to the last column (e.g., the last column of the second row):

```
>> mat(2,end)
ans =
   5
```

## Changing dimensions

In addition to the transpose operator, MATLAB has several built-in functions that change the dimensions or configuration of matrices, including `reshape`, `fliplr`, `flipud`, and `rot90`.

The `reshape` function changes the dimensions of a matrix. The following matrix variable `mat` is 3 x 4; in other words it has 12 elements.

```
>> mat = round(rand(3,4)*100)
   14   61    2   94
   21   28   75   47
   20   20   45   42
```

**Important**

In programming applications, it is better not to assume that the dimensions of a vector or matrix are known. Instead, to be general, use either the `length` or `numel` function to determine the number of elements in a vector, and use `size` (and store the result in two variables) for a matrix.

These 12 values could instead be arranged as a 2 x 6 matrix, 6 x 2, 4 x 3, 1 x 12, or 12 x 1. The reshape function iterates through the matrix columnwise. For example, when reshaping mat into a 2 x 6 matrix, the values from the first column in the original matrix (14, 21, and 20) are used first, then the values from the second column (61, 28, 20), and so forth.

```
>> reshape(mat,2,6)
ans =
   14  20  28   2  45  47
   21  61  20  75  94  42
```

Note that in these examples mat is unchanged; instead, the results are stored in the default variable ans each time.

The fliplr function “flips” the matrix from left to right (in other words, the leftmost column, the first column, becomes the last column and so forth), and the flipud function flips up to down.

```
>> mat
mat =
   14  61   2  94
   21  28  75  47
   20  20  45  42
```

```
>> fliplr(mat)
ans =
   94   2  61  14
   47  75  28  21
   42  45  20  20
```

```
>> mat
mat =
   14  61   2  94
   21  28  75  47
   20  20  45  42
```

```
>> flipud(mat)
ans =
   20  20  45  42
   21  28  75  47
   14  61   2  94
```

The rot90 function rotates the matrix counterclockwise 90 degrees, so for example, the value in the top right corner becomes instead the top left corner and the last column becomes the first row.

```
>> mat
mat =
 14   61    2   94
 21   28   75   47
 20   20   45   42
```

```
>> rot90(mat)
ans =
 94   47   42
  2   75   45
 61   28   20
 14   21   20
```

### QUICK QUESTION!

Is there a rot180 function? Is there a rot-90 function (to rotate clockwise)?

If a negative number is passed for n, the rotation would be in the opposite direction, that is, clockwise.

Answer: Not exactly, but a second argument can be passed to the rot90 function, which is an integer n the function will rotate 90 * n degrees. The integer can be positive or negative. For example, if it is 2 passed, the function will rotate the matrix 180 degrees (so, it would be the same as rotating the result of rot90 another 90 degrees).

```
>> mat
mat =
 14   61    2   94
 21   28   75   47
 20   20   45   42
```

```
>> rot90(mat, -1)
ans =
 20   21   14
 20   28   61
 45   75    2
 42   47   94
```

```
>> rot90(mat, 2)
ans =
 42   45   20   20
 47   75   28   21
 94    2   61   14
```

The function repmat can be used to create a matrix; repmat(mat,m,n) creates a larger matrix that consists of an m x n matrix of copies of mat. For example, here is a 2 x 2 random matrix:

```
>> Intmat = round(rand(2)*100)
Intmat =
 50   34
 96   59
```

Replicating this matrix six times as a 3 x 2 matrix would produce copies of intmat in this form:

| intmat | intmat |
| :--- | :--- |
| intmat | intmat |
| intmat | intmat |

```
>> repmat(intmat,3,2)
ans =
   50   34   50   34   50   34
   96   59   96   59   96   59
   50   34   50   34   50   34
   96   59   96   59   96   59
   50   34   50   34   50   34
   96   59   96   59   96   59
```

## 1.6.5 Using functions with vectors and matrices

Since MATLAB is written to work with vectors and matrices, an entire vector or matrix can be passed as an argument to a function. MATLAB will evaluate the function on every element, and return as a result a vector or matrix with the same dimensions as the original. For example, we could pass the following vector vec to the abs function to get the absolute value of every element.

```
>> vec = -3:4
vec =
  -3  -2  -1   0   1   2   3   4

>> abs(vec)
ans =
   3   2   1   0   1   2   3   4
```

The original vector vec has eight elements, and since the abs function is evaluated for every element, the resulting vector also has eight elements.

This also would be the case for matrices; the result will be the same size as the input:

```
>> mat = round(rand(2,3)*10-5)
mat =
  -3  -2   2
   3   0   4

>> abs(mat)
ans =
   3   2   2
   3   0   4
```

We will see much more on operations and functions of arrays (vectors and matrices) in Chapters 4, 5, and 12.

## 1.6.6 Empty vectors

An empty vector (i.e., a vector that stores no values) can be created using empty square brackets:

```
>> evec = []
evec =
[]
```

```
>> length(evec)
ans =
0
```

Values can then be added to an empty vector by concatenating, or adding, values to the existing vector. The following statement takes what is currently in evec, which is nothing, and adds a 4 to it.

```
>> evec = [evec 4]
evec =
4
```

The following statement takes what is currently in evec, which is 4, and adds an 11 to it.

```
>> evec = [evec 11]
evec =
4   11
```

This can be continued as many times as desired, to build a vector up from nothing. Sometimes this is necessary, although generally it is not a good idea if it can be avoided because it can be quite time consuming.

Empty vectors can also be used to delete elements from vectors. For example, to remove the third element from a vector, the empty vector is assigned to it:

```
>> vec = 1:5
vec =
1   2   3   4   5
```

```
>> vec(3) = []
vec =
1   2   4   5
```

The elements in this vector are now numbered 1 through 4.

Subsets of a vector could also be removed. For example,

```
>> vec = 1:8
vec =
1   2   3   4   5   6   7   8
```

Note There is a difference between having an empty vector variable and not having the variable at all.

```
>> vec(2:4) = []
vec =
     1     5     6     7     8
```

Individual elements cannot be removed from matrices, since matrices always have to have the same number of elements in every row.

```
>> mat = [7 9 8; 4 6 5]
mat =
     7     9     8
     4     6     5
```

```
>> mat(1,2) = [];
??? Indexed empty matrix assignment is not allowed.
```

However, entire rows or columns could be removed from a matrix. For example, to remove the second column:

```
>> mat(:,2) = []
mat =
     7     8
     4     5
```

Also, if linear indexing is used with a matrix to delete an element, the matrix will be reshaped into a vector.

```
>> mat = [7 9 8; 4 6 5]
mat =
     7     9     8
     4     6     5
```

```
>> mat(3) = []
mat =
     7     4     6     8     5
```

## PRACTICE 1.7

Think about what would be produced by the following sequence of statements and expressions, and then type them in to verify your answers.

```
m = [1:4; 3 11 7 2]
m(2,3)
m(:,3)
m(4)
size(m)
numel(m)
reshape(m,1,numel(m))
vec = m(:);
vec(2) = 5
vec(3) = []
vec(5) = 8
vec = [vec(1)]
```

## 1.6.7 Three-dimensional matrices

The matrices that have been shown so far have been two dimensional; these matrices have rows and columns. Matrices in MATLAB are not limited to two dimensions, however. In fact, in Chapter 14 we will see image applications in which *three-dimensional matrices* are used. For a three-dimensional matrix, imagine a two-dimensional matrix as being flat on a page, and then the third dimension consists of more pages on top of that one (so, they are stacked on top of each other).

Here is an example of creating a three-dimensional matrix. First, a two-dimensional matrix *mat* is created. It is modified by flipping it up and down and left to right. This new matrix *newm* is made into the third dimension of the original by extending it. Note that we end up with a matrix that has two layers, each of which is 3 x 5. The resulting three-dimensional matrix has dimensions 3 x 5 x 2.

```
>> mat = reshape(1:15,3,5)
mat =
   1  4  7  10  13
   2  5  8  11  14
   3  6  9  12  15
```

```
>> newm = fliplr(flipud(mat))
newm =
  15  12  9  6  3
  14  11  8  5  2
  13  10  7  4  1
```

```
>> mat(:,:,2) = newm
mat(:,:,1) =
   1  4  7  10  13
   2  5  8  11  14
   3  6  9  12  15
```
