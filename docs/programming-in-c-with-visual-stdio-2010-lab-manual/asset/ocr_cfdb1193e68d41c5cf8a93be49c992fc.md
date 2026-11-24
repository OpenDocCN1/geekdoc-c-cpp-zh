```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;
            // Iterate over the columns in the row in matrix1
            // Iterate over the rows in the column in matrix2
            for (int cell = 0; cell < mcolumns_m2rows; cell++)
            {
            }
        }
    }
    ...
}
```

5. In the body of this `for` loop, multiply the value in `matrix1[cell, row]` with the value in `matrix2[column, cell]`, and then add the result to accumulator.

Your code should resemble the following code example.

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;

            // Iterate over the columns in the row in matrix1
            // Iterate over the rows in the column in matrix2
            for (int cell = 0; cell < mcolumns_m2rows; cell++)
            {
                // Multiply the value in the current column in the
                // current row in matrix1 with the value in the
                // current row in the current column in matrix2 and
                // add the result to accumulator
                accumulator +=
                    matrix1[cell, row] * matrix2[column, cell];
            }
        }
    }
    ...
}
```