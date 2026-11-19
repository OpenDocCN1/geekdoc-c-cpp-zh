# # Referencing Array Indexes

To reference the value of individual elements in an array, a special notation is used:

Array Reference Syntax:

```
arrayname[indexpos]
```

Array Reference Semantics:

The indexpos is evaluated as an integer to indicate the specific location in the indicated array arrayname.

This notation can be used for both referencing elements in an array, and changing them by placing the notation on the left-side of the assignment statement.

To reference an element in a multidimensional array, each element index (row/column/etc.) is referenced inside their own separate pair of square brackets.

```
arrayname[row_index] [column_index]
```

```
arrayname[row] [column] [level]
```

```
int A[10], C[5], D[3][2];
char name[5];
name[2] = 'X';
A[9] = C[3];
D[0][0] = 50;
```

![](bbox=[0.523, 0.643, 0.763, 0.893])