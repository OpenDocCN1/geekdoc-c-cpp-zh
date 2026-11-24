

![](img/072322c3be4443731901ac3fb2a79d1a_580_0.png)

Furthermore, the number of columns declared for the parameter must be *exactly* the same as the number of columns in the caller's array. As you can tell from Figure 11.12, if there is any discrepancy in the number of columns, the function will access the wrong array element in memory.

Our AnotherFunc function works for a two-dimensional array of any number of rows, as long as the array has exactly four columns. In practice, we seldom write programs that use arrays with a varying number of rows but the same number of columns. To avoid problems with mismatches in argument and parameter sizes, it's practical to use a typedef statement to define a two-dimensional array type and then declare both the argument and the parameter to be of that type. For example, we might make the declarations

```cpp
const int NUM_ROWS = 10;
const int NUM_COLS = 20;
typedef int ArrayType[NUM_ROWS][NUM_COLS];
```

and then write the following general-purpose function that initializes all elements of an array to a specified value:

```cpp
void Initialize(ArrayType table, int initialVal)
// Pre:  initialVal has an appropriate value
// Post: table[0..NUM_ROWS-1][0..NUM_COLS-1] has been set to initialVal
{
    int row;
    int col;
    for (row = 0; row < NUM_ROWS; row++)
       for (col = 0; col < NUM_COLS; col++)
          table[row][col] = initialVal;
}
```

The calling code could then declare and initialize one or more arrays of type ArrayType by making calls to the Initialize function. For example:

```
ArrayType delta;
ArrayType gamma;
Initialize(delta, 0);
Initialize(gamma, -1);
...
```

- 11.5.1 Write the heading for a function that accepts the `temps` array of Exercise 11.1.3 and its length as parameters. Call the function `Quick`, and have it be a `void` function. (pp. 552–554)
- 11.5.2 What does the C++ compiler do if you provide the size of an array of one dimension in a parameter declaration? (p. 552)
- 11.5.3 Why can you omit the size of the first dimension but not the second dimension in a two-dimensional array? (p. 552)
- 11.5.4 What part of an array is passed as an argument to a function? (p. 552)

## 11.6 Processing Two-Dimensional Arrays

Processing data in a two-dimensional array generally means accessing the array in one of four patterns: randomly, along rows, along columns, or throughout the entire array. Each of these methods may also involve subarray processing.

The simplest way to access a component is to look directly in a given location. For example, a user might enter map coordinates that we use as indexes into an array of street names to access the desired name at those coordinates. This process is referred to as random access because the user may enter any set of coordinates at random.

In many cases, we might wish to perform an operation on all the elements of a particular row or column in an array. Consider the `hiTemp` array defined previously, in which the rows represent weeks of the year and the columns represent days of the week. If we wanted to find the average high temperature for a given week, we would sum the values in that row and divide by 7. If we wanted to find the average high temperature for a given day of the week, we would sum the values in that column and divide by 52. The former case is access by row; the latter case is access by column.

Now suppose that we wish to determine the average high temperature for the year. We must access every element in the array, sum their values, and divide by 364. In this case, the order of access—by row or by column—is not important. (The same is true when we initialize every element of an array to zero.) This is access throughout the array.

Sometimes we must access every array element in a particular order, either by rows or by columns. For example, if we wanted the average high temperature for every week, we would run through the entire array, taking each row in turn. However, if we wanted the average high temperature for each day of the week, we would run through the array one column at a time.

Let's take a closer look at these patterns of access by considering four common examples of array processing.

- 1. Sum the rows.
- 2. Sum the columns.
- 3. Initialize the array to all zeros (or some special value).
- 4. Print the array.

First, let's define some constants and variables using general identifiers, such as row and col, rather than problem-dependent identifiers. Then, let's look at each algorithm in terms of generalized two-dimensional array processing.

```cpp
const int NUM_ROWS = 50;
const int NUM_COLS = 50;

int table[NUM_ROWS][NUM_COLS]; // A two-dimensional array
int row; // A row index
int col; // A column index
int total; // A variable for summing
```

### Sum the Rows

Suppose we want to sum row number 3 (the fourth row) in the array and print the result. We can do this easily with a For loop:

```cpp
total = 0;
for (col = 0; col < NUM_COLS; col++)
    total = total + table[3][col];
cout << "Row sum: " << total << endl;
```

This For loop runs through each column of table, while keeping the row index fixed at 3. Every value in row 3 is added to total.

Now suppose we want to sum and print two rows—row 2 and row 3. We can use a nested loop and make the row index a variable:

```cpp
for (row = 2; row < 4; row++)
{
    total = 0;
    for (col = 0; col < NUM_COLS; col++)
        total = total + table[row][col];
    cout << "Row sum: " << total << endl;
}
```

The outer loop controls the rows, and the inner loop controls the columns. For each value of row, every column is processed; then the outer loop moves to the next row. In the first iteration of the outer loop, row is held at 2 and col goes from 0 through NUM_COLS-1. Therefore, the array is accessed in the following order:

```
table[2][0] [2][1] [2][2] [2][3] ... [2][NUM_COLS-1]
```

In the second iteration of the outer loop, row is incremented to 3, and the array is accessed as follows:

```
table[3][0] [3][1] [3][2] [3][3] ... [3][NUM_COLS-1]
```

![](img/072322c3be4443731901ac3fb2a79d1a_583_0.png)

We can generalize this row processing to run through every row of the array by having the outer loop run from 0 through NUM_ROWS-1. However, if we want to access only part of the array (subarray processing), given variables declared as

```cpp
int rowsFilled; // Data is in 0..rowsFilled-1
int colsFilled; // Data is in 0..colsFilled-1
```

then we write the code fragment as follows:

```cpp
for (row = 0; row < rowsFilled; row++)
{
    total = 0;
    for (col = 0; col < colsFilled; col++)
        total += table[row][col];
    cout << "Row sum: " << total << endl;
}
```

FIGURE 11.13 illustrates subarray processing by row.

### Sum the Columns Revised

Before we look at different processing algorithms, let's do what we did with our one-dimensional array: Let's redesign our structure to be a record that contains the array and two variables, rowsFilled and colsFilled. Rather than look at the algorithms as code fragments, we look at them as functions.

```cpp
struct TwoDArray
{
    int rowsFilled; // Rows with actual data
    int colsFilled; // Columns with actual data
    ArrayType table; // Two-dimensional array
};
```

```
TwoDArray structure;
```

The algorithm for summing a specific row in a two-dimensional array is encapsulated into the following function:

```cpp
int SumRows(TwoDArray structure, int rowNum)
// This function returns the sum of
// structure.table[rowNum][0..colsFilled]
{
   int total = 0;
   for (int col = 0; col < structure.colsFilled; col++)
      total = total + structure.table[rowNum][col];
   return total;
}
```

The following function uses function PrintRowSums to print the sums of each of the rows, calling SumRows to do the summing:

```cpp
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

### Sum the Columns

Suppose we want to sum and print each column. The code to perform this task follows. Again, we have generalized the code to sum only the portion of the array that contains valid data.

```cpp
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

