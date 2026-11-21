both the number of rows and columns), or two arguments (first the number of rows then the number of columns).

```
>> zeros(3)
ans =
 0  0  0
 0  0  0
 0  0  0
```

```
>> ones(2,4)
ans =
 1  1  1  1
 1  1  1  1
```

Examples of other special matrix functions appear in Chapter 12.

# Referring to and modifying matrix elements

To refer to matrix elements, the row and then the column subscripts are given in parentheses (always the row first and then the column). For example, this creates a matrix variable mat and then refers to the value in the second row, third column of mat:

```
>> mat = [2:4; 3:5]
mat =
 2  3  4
 3  4  5
```

```
>> mat(2,3)
ans =
 5
```

This is called subscripted indexing; it uses the row and column subscripts. It is also possible to refer to a subset of a matrix. For example, this refers to the first and second rows, second and third columns:

```
>> mat(1:2,2:3)
ans =
 3  4
 4  5
```

Using a colon for the row subscript means all rows, regardless of how many, and using a colon for the column subscript means all columns. For example, this refers to all columns within the first row, or in other words the entire first row:

```
>> mat(1,:)
ans =
 2  3  4
```