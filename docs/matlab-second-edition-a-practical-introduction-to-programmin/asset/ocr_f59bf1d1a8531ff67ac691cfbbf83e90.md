```
```
mat =
  3   5   7
  9  33  11
```
```

```
```
>> numel(mat)
ans =
   6
```
```

For vectors, this is equivalent to the length of the vector. For matrices, it is the product of the number of rows and columns.

MATLAB also has a built-in expression `end` that can be used to refer to the last element in a vector; for example, `v(end)` is equivalent to `v(length(v))`. For matrices, it can refer to the last row or column. So, for example, using `end` for the row index would refer to the last row.

In this case, the element referred to is in the first column of the last row:

```
```
>> mat = [1:3; 4:6]'
mat =
   1   4
   2   5
   3   6
```
```

```
```
>> mat(end,1)
ans =
   3
```
```

Using `end` for the column index would refer to the last column (e.g., the last column of the second row):

```
```
>> mat(2,end)
ans =
   5
```
```

This can only be used as an index.

# Changing dimensions

In addition to the transpose operator, MATLAB has several built-in functions that change the dimensions or configuration of matrices, including `reshape`, `fliplr`, `flipud`, and `rot90`.

The `reshape` function changes the dimensions of a matrix. The following matrix variable `mat` is 3 x 4; in other words it has 12 elements.

```
```
>> mat = round(rand(3,4)*100)
   14   61    2   94
   21   28   75   47
   20   20   45   42
```
```

**Important**

In programming applications, it is better not to assume that the dimensions of a vector or matrix are known. Instead, to be general, use either the `length` or `numel` function to determine the number of elements in a vector, and use `size` (and store the result in two variables) for a matrix.