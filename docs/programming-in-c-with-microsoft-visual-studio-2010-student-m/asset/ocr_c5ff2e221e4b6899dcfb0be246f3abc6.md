+   6. After the closing brace of the innermost **for** loop, store the value in accumulator in the **result** array. The value should be stored in the cell that the column and row variables have identified. Your code should resemble the following code example.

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

# Task 4: Display the results and test the application

+   1. In the buttonCalculate_Click method, delete the comment TODO Task 4 Display the result. The starter code contains a method called initializeGrid that displays the contents of an array in a Grid control in the WPF window. Add a statement that calls this method. Specify that the method should use the grid3 Grid control to display the contents of the result array. Your code should resemble the following code example.