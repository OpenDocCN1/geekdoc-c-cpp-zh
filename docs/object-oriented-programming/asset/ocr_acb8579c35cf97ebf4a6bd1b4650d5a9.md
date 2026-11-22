+   - col_no is the column number in multi-dimensional array

+   - col_val is the value that will be stored at the specified column number of the specified row.

See the following example to initialize a multi-dimensional array:

```
```
even_no[0][0] = 2;
even_no[0][1] = 4;
even_no[0][2] = 6;
even_no[1][0] = 8;
even_no[1][1] = 10;
even_no[1][2] = 12;
even_no[2][0] = 14;
even_no[2][1] = 16;
even_no[2][2] = 18;
```
```

You can also initialize a multi-dimensional array at the time of declaration. If you initialize a multi-dimensional array at the time of declaration then you do not need to use the `new` keyword to assign memory to array elements. You also do not need to specify the size of an array. Syntax to initialize an array at the time of declaration is as follows:

```
```
data_type var_name [ ] [ ] = {{{row0_col0, row0_col1, row0_coln}, { row1_col0, row1_col1, row1_coln}}};
```
```

In the preceding syntax:

+   - `data_type` is the data type of a multi-dimensional array, which specifies the type of elements that will be stored in a multi-dimensional array.

+   - `var_name` is the name of the array.

+   - `row0_col0` in the second curly braces is representing an array element in 0th row at 0th column. One curly brace represents one row while the column number can be extended up to nth size.

+   - `row1_col0` in the third curly braces is representing an array element in 1st row at 0th column.

While initializing an array at the time of declaration, you also do not need to specify row numbers. This is because, the JVM at runtime itself calculates the row numbers based on the total number of the curly braces separated by commas in the multi-dimensional array. Therefore, the JVM internally assigns memory to the multi-dimensional array on the basis of the calculated array size. The following example initializes a multi-dimensional array, `odd_no` at the time of array declaration:

```
```
int odd_no [ ] [ ] = {{3, 5, 7}, {1, 7, 9}, {5, 55, 35}};
```
```

A multi-dimensional array with same column numbers for all the rows can be called as even multi-dimensional array. In Java, you can also create a multi-dimensional array with varied column numbers.

# Creating an Uneven Multi-dimensional Array

A multi-dimensional array with varied column numbers for the rows is known as uneven multi-dimensional array. The process to declare an uneven multi-dimensional array is same as of declaring an even multi-dimensional array. However, the process to create an uneven multi-