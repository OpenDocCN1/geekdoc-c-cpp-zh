For the cumsum and cumprod functions, again they return the cumulative sum or product of every column. The resulting matrix will have the same dimensions as the input matrix.

```
```
>> mat
mat =
 3  16  1   1  14
 9  20  17  16   8
 19  14  19  15  14
```
```

```
```
>> ans = cumsum(mat)
ans =
 3   16   1   14   8
 12  36  18  30  22
 31  50  37  45  26
```
```

# ## 2.3 SCALAR AND ARRAY OPERATIONS ON VECTORS AND MATRICES

Numerical operations can be done on entire vectors or matrices. For example, let's say that we want to multiply every element of a vector v by 3.

In MATLAB, we can simply multiply v by 3 and store the result back in v in an assignment statement:

```
```
>> v = [3 7 2 1];
>> v = v*3
v =
 9  21  6  3
```
```

As another example, we can divide every element by 2:

```
```
>> v = [3 7 2 1];
>> v/2
ans =
 1.5000   3.5000   1.0000   0.5000
```
```

To multiply every element in a matrix by 2:

```
```
>> mat = -[4:6; 3:-1:1]
mat =
 4   5   6
 3   2   1
```
```

```
```
>> ans = mat * 2
ans =
 8   10   12
 6    4    2
```
```

This operation is referred to as scalar multiplication. We are multiplying every element in a vector or matrix by a scalar (or dividing every element in a vector or a matrix by a scalar).