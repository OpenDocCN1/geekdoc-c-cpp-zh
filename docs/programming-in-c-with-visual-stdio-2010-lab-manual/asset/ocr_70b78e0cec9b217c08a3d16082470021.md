using the GetLength method of the first dimension of the array. Initialize m1rows with the number of rows in the matrix1 array by using the GetLength method of the second dimension of the array. Initialize m2columns with the number of columns in the matrix2 array.

Your code should resemble the following code example.

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Discover the dimensions of the input matrices
    // (Remember that the number of columns in the first matrix will
    // always be the same as the number of rows in the second matrix)
    int m1columns = m2rows = matrix1.GetLength(0);
    int m1rows = matrix1.GetLength(1);
    int m2columns = matrix2.GetLength(0);
    ...
}
```

# Task 3: Multiply the two input matrices and calculate the result

+   1. In the buttonCalculate_Click method, delete the comment TODO Task 3 Calculate the result. Define a for loop that iterates through all of the rows in the matrix1 array. The dimensions of an array are integers, so use an integer variable called row as the control variable in this for loop. Leave the body of the for loop blank; you will add code to this loop in the next step.

Your code should resemble the following code example.

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
    }
    ...
}
```

+   2. In the body of the for loop, add a nested for loop that iterates through all of the columns in the matrix2 array. Use an integer variable called column as the control variable in this for loop. Leave the body of this for loop blank.

Your code should resemble the following code example.