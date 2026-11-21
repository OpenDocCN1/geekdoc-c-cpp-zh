```
```matlab
>> vec = -2:1
vec =
 -2 -1  0  1
>> length(vec)
ans =
  4
>> size(vec)
ans =
  1   4
```
```

To create the following matrix variable mat, iterators are used on the two rows and then the matrix is transposed so that it has three rows and two columns or, in other words, the size is 3 x 2.

```
```matlab
>> mat = [1:3; 5:7]'
mat =
 1  5
 2  6
 3  7
```
```

The size function returns the number of rows and then the number of columns, so to capture these values in separate variables we put a vector of two variables on the left of the assignment. The variable r stores the first value returned, which is the number of rows, and c stores the number of columns.

```
```matlab
>> [r, c] = size(mat)
r =
 3
c =
 2
```
```

Note that this example demonstrates very important and unique concepts in MATLAB: the ability to have a function return multiple values and the ability to have a vector of variables on the left side of an assignment in which to store the values.

If called as just an expression, the size function will return both values in a vector:

```
```matlab
>> size(mat)
ans =
 3  2
```
```

For a matrix, the length function will return either the number of rows or the number of columns, whichever is largest (in this case the number of rows, 3).

```
```matlab
>> length(mat)
ans =
 3
```
```