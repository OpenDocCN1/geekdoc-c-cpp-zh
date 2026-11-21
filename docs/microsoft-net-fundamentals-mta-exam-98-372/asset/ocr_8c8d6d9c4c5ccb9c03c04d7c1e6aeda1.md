3. Run the project. A console window displays the output as shown in Figure 2-5.

# Figure 2-5
Working with a single-dimensional array

![](bbox=[0.253, 0.1, 0.729, 0.342])

# Understanding Multi-Dimensional Arrays

It is also possible to have multi-dimensional arrays. A **_two-dimensional array_** can be thought of as a table in which each cell is an array element and can be addressed by using the row number and column number to which it belongs. Both the row number and column number are indexed by zero.

The following is an example of how a two-dimensional array is declared and initialized:

```
int[,] numbers = new int[3, 4]
{
    { 11, 7, 50, 45 },
    { 18, 35, 47, 24 },
    { 89, 67, 84, 34 },
};
```

> **TAKE NOTE**
> An array can have a maximum of 32 dimensions.

This array is equivalent to creating a table with 3 rows and 4 columns. The expression numbers[2, 3] refers to an item at the third row and fourth column of an array by the name numbers, which in this case is 34. (Remember that the arrays are zero-based. Therefore a row index 2 represents the third row and the column index of 3 represents the fourth column).

The Length property for a multi-dimensional array returns the total count of all the items in the array. The GetLength method returns the number of size of a given dimension (where dimension is specified as a zero-based index). The two-dimensional array shown above, numbers, has a total of 12 items. It's first dimension is of size 3 and the second dimension is of the size 4:

```
Console.WriteLine(numbers.Length); // 12
Console.WriteLine(numbers.GetLength(0)); // 3
Console.WriteLine(numbers.GetLength(1)); // 4
```