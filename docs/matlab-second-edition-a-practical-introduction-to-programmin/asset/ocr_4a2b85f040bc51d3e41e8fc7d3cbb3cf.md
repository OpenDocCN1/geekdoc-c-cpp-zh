This is not very general, however, and is therefore not preferable.

For matrices, MATLAB unwinds the matrix column by column. For example, consider the following random 2 x 3 matrix:

```
```
>> mat = [5 9 8; 4 1 10]
mat =
     5     9     8
     4     1    10
```
```

Specifying one conversion character and then the newline character will print the elements from the matrix in one column. The first values printed are from the first column, then the second column, and so on.

```
```
>> fprintf('%d\n', mat)
5
4
9
1
8
10
```
```

If three of the %d conversion characters are specified, the fprintf will print three numbers across on each line of output, but again the matrix is unwound column by column. It again prints first the two numbers from the first column (across the first row of output), then the first value from the second column, and so on.

```
```
>> fprintf('%d %d %d\n', mat)
5 4 9
1 8 10
```
```

If the transpose of the matrix is printed, however, using the three %d conversion characters, the matrix is printed as it appears when created.

```
```
>> fprintf('%d %d %d\n', mat') % Note the transpose
5 9 8
4 1 10
```
```

For vectors and matrices, even though formatting cannot be specified, the disp function may be easier to use in general than fprintf because it displays the result in a straightforward manner. For example,

```
```
>> mat = [15 11 14; 7 10 13]
mat =
    15    11    14
     7    10    13
>> disp(mat)
    15    11    14
     7    10    13
```
```