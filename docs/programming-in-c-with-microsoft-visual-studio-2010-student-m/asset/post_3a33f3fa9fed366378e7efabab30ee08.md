
- 6. After the closing brace of the innermost **for** loop, store the value in accumulator in the **result** array. The value should be stored in the cell that the column and row variables have identified. Your code should resemble the following code example.

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < mRows; row++)
    {
        for (int column = 0; column < mColumns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;
            // Iterate over the columns in the row in matrix1
            for (int cell = 0; cell < mColumns_mRows; cell++)
            {
                // Multiply the value in the current column in the
                // current row in matrix1 with the value in the
                // current row in the current column in matrix2 and
                // add the result to accumulator
                accumulator +=
                matrix1[cell, row] * matrix2[column, cell];
            }
            result[column, row] = accumulator;
        }
    }
    ...
}
```

### Task 4: Display the results and test the application

- 1. In the buttonCalculate_Click method, delete the comment TODO Task 4 Display the result. The starter code contains a method called initializeGrid that displays the contents of an array in a Grid control in the WPF window. Add a statement that calls this method. Specify that the method should use the grid3 Grid control to display the contents of the result array. Your code should resemble the following code example.

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Display the results of your calculation in the third Grid
    //initializeGrid(grid3, result);
}
```

- 2. Build the solution and correct any errors:

- * On the Build menu, click Build Solution. Correct any errors.

- 3. Run the application in Debug mode:

- * On the Debug menu, click Start Debugging

- 4. In the MainWindow window, define Matrix 1 as a 3x2 matrix and define Matrix 2 as a 3x3 matrix.

> Note: The number of rows in the Matrix 2 matrix is determined by the number of columns in the Matrix 1 matrix.

- a. In the first ComboBox control, select Matrix 1: 3 Columns.

- b. In the second ComboBox control, select Matrix 1: 2 Rows.

- c. In the third ComboBox control, select Matrix 2: 3 Columns.

- 5. Specify the values for the cells in the matrices as shown in the following tables.

| Matrix 1 | | |
| --- | --- | --- |
| 1 | 5 | -9 |
| 3 | -7 | 11 |

| Matrix 2 | | |
| --- | --- | --- |
| 2 | -8 | 14 |
| 4 | -10 | 16 |
| 6 | -12 | 18 |

- 6. Click Calculate. Verify that the Result matrix displays the values in the following table.

| Result | | |
| --- | --- | --- |
| -32 | 50 | -68 |
| 44 | -86 | 128 |

- 7. Change the data in Matrix 2 as shown in the following table.

| Matrix 2 | | |
| --- | --- | --- |
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 0 | 0 | 1 |

- 8. Click Calculate. Verify that the Result matrix displays the values in the following table.

| Result | | |
| --- | --- | --- |
| 1 | 5 | -9 |
| 3 | -7 | 11 |

Matrix 2 is an example of an identity matrix. When you multiply a matrix by an identity matrix, the result is the same data as defined by the original matrix (it is the matrix equivalent of multiplying a value by 1 in regular arithmetic). In this case, the values in the Result matrix are the same as those in Matrix 1.

- 9. Change the data in Matrix 2 again, as shown in the following table.

| Matrix 2 | | |
| --- | --- | --- |
| -1 | 0 | 0 |
| 0 | -1 | 0 |
| 0 | 0 | -1 |

- 10. Click Calculate. Verify that the Result matrix displays the values in the following table.

| Result | | |
| --- | --- | --- |
| -1 | -5 | 9 |
| -3 | 7 | -11 |

This time, the values in Result are the same as those in Matrix 1 except that the sign of each element is inverted (Matrix 2 is the matrix equivalent of -1 in regular arithmetic).

- 11. Close the MainWindow window.

- 12. Close Visual Studio:

- • On the File menu, click Exit.

## Declaring and Calling Methods

### Lab 3: Declaring and Calling Methods

### Exercise 1: Calculating the Greatest Common Divisor of Two Integers by Using Euclid's Algorithm

### Task 1: Open the starter project

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.

- 2. Open Microsoft® Visual Studio® 2010:

- • Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

- 3. Import the code snippets from the E:\Labfiles\Lab 3\Snippets folder:

- a. In Visual Studio, on the Tools menu, click Code Snippets Manager.

- b. In the Code Snippets Manager dialog box, click Add.

- c. In the Code Snippets Directory dialog box, move to the E:\Labfiles \Lab 3\Snippets folder, and then click Select Folder.

- d. In the Code Snippets Manager dialog box, click OK.

- 4. Open the Euclid solution in the E:\Labfiles\Lab 3\Ex1\Starter folder:

- a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.

- b. In the Open Project dialog box, move to the E:\Labfiles\Lab 3\Ex1 \Starter folder, click Euclid.sln, and then click Open.

### Task 2: Implement Euclid's algorithm

- 1. Review the task list:

- a. If the task list is not already visible, on the View menu, click Task List.

- b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

- 2. Use the Task List window to navigate to the TODO Exercise 1, Task 2 task. This task is located in the GCDAlgorithms.cs file:

- a. If the task list is not already visible, on the View menu, click Task List.

- b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

- c. In the Task List window, double-click TODO Exercise 1, Task 2.

- 3. In the GCDAlgorithms class, remove the TODO Exercise 1, Task 2 comment and declare a public static method called FindGCDEuclid. The method should accept two integer parameters called a and b, and return an integer value.
Your code should resemble the following code example.

```
...
static class GCDAlgorithms
{
    public static int FindGCDEuclid(int a, int b)
    {
    }
}
...
```

- 4. In the FindGCDEuclid method, add code that calculates and returns the greatest common divisor (GCD) of the values specified by the parameters a and b by using Euclid's algorithm.
- Euclid's algorithm works as follows:
- a. If a is zero, the GCD of a and b is b.
- b. Otherwise, repeatedly subtract b from a (when a is greater than b) or subtract a from b (when b is greater than a) until b is zero.
- c. The GCD of the two original parameters is the new value in a.
- Your code should resemble the following code example.

```
...
static class GCDAlgorithms
{
    public static int FindGCDEuclid(int a, int b)
    {
        if (a == 0) return b;
        while (b != 0)
        {
            if (a > b)
            {
                a = a - b;
            }
            else
            {
                b = b - a;
            }
        }
        return a;
    }
}
...
```

### Task 3: Test the FindGCDEuclid method

- 1. Use the Task List window to navigate to the TODO Exercise 1, Task 3 task.

This task is located in the MainWindow.xaml.cs file. This is the code-behind file for a Windows® Presentation Foundation (WPF) window that you will use to test the FindGCDEuclid method and display the results:

- • In the Task List window, double-click TODO Exercise 1, Task 3.

- 2. Remove the TODO Exercise 1, Task 3 comment, add code to call the static FindGCDEuclid method of the GCDAlgorithms class, and display the results in the resultEuclid label control. In the method call, use the firstNumber and secondNumber variables as arguments (these variables contain values that the user enters in the WPF window). Finally, the result should be formatted as the following code example shows.

```
Euclid: result
```

Hint: Set the Content property of a label control to display data in a label. Use the String.Format method to create a formatted string.

Your code should resemble the following code example.
