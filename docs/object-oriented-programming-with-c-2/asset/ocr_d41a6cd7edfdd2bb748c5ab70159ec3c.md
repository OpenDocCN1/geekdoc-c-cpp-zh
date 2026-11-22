```
}
return 0;
}
```

Input-Output:
Enter the elements of a
1 2 3 4 5 6 7 8 9
The matrix a
1 2 3
4 5 6
7 8 9

# Explanation

In Program 8.7, a has been declared to be an array of two dimensions, with rowsize 3, colsize 3, and thus it can accommodate a table of values (matrix) consisting of 3 rows and 3 columns. As can be seen, both while reading into the array and reading from the array to display them, two loops have been used. The outer loop (i loop) is used to select each row of the table, the inner loop (j loop) is used to select each element in the row selected by i loop.

+   When i = 0(First row )
+   j ranges from 0 to 2 to select all the elements of the first row.
+   i = 1(Second row )
+   j ranges from 0 to 2 to select all the elements of the second row.
+   i = 2(Third row )
+   j ranges from 0 to 2 to select all the elements of the third row.

All the elements of the table is thus accessed.

# Initialization of two-dimensional arrays:

We can initialize a 2-d array also while declaring it, just as we initialize 1-d arrays. There are two forms of initializing a 2-d array:

# First form.

First form of initializing a 2-d array is as follows:

```
data-type variable-name[rowsize] [colsize]={initializer-list};
```

data-type refers to any data type supported by C++. variable-name refers to array name. rowsize indicates the no. of rows, colsize indicates the no. of columns of the array. initializer-list is a comma separated list of values of type data-type or compatible with data-type.

If the no. of values in initializer-list is equal to the product of rowsize and colsize, the first rowsize values in the initializer-list will be assigned to the first row, the second rowsize values will be assigned to the second row of the array and so on.

# EXAMPLE

```
int a[2][3] = { 2, 3, 4, 5, 6, 7};
```

Since colsize is 3, the first 3 values of the initializer-list are assigned to the first row of a and the next 3 values are assigned to the second row of a as shown hereinafter.

| 2 | 3 | 4 |
|---|---|---|
| 5 | 6 | 7 |