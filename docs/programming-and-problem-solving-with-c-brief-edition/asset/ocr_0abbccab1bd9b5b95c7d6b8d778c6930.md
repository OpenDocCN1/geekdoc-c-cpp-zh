The following function uses function PrintRowSums to print the sums of each of the rows, calling SumRows to do the summing.

```
void PrintRowSums(TwoDArray structure)
{
   for (int row = 0; row < structure.rowsFilled; row++)
   {
      cout << "Row " << row << ": " << SumRows(structure, row)
           << endl;
   }
}
```

Why did we break the process of printing the sums of the rows of a two-dimensional array into two functions? Good style dictates that a function should accomplish only one task: The second function calls the first to return the row sum and then prints it.

# Sum the Columns

Suppose we want to sum and print each column. The code to perform this task follows. Again, we have generalized the code to sum only the portion of the array that contains valid data.

```
int SumCols(TwoDArray structure, int colNum)
   // This function returns the sum of
   // structure.table[0..rowsFilled][colNum]
{
   int total = 0;
   for (int row = 0; row < structure.rowsFilled; row++)
      total = total + structure.table[row][colNum];
   return total;
}
```

In this case, the outer loop controls the column, and the inner loop controls the row. All of the components in the first column are accessed and summed before the outer loop index changes and the components in the second column are accessed. FIGURE 11.14 illustrates subarray processing by column.

# Initialize the Array

As with one-dimensional arrays, we can initialize a two-dimensional array either by initializing it in its declaration or by using assignment statements. If the array is small, the simplest course of action is to initialize it in its declaration. To initialize a two-row by three-column array to look like this:

```
14   3  -5
 0  46   7
```

we can use the following declaration:

```
int table[2][3] =
{
   {14,  3, -5},
   {0, 46,  7}
};
```