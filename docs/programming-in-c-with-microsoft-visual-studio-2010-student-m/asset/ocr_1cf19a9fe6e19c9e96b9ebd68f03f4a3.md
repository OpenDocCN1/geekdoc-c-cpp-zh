MatrixNotCompatibleException exception, by using the matrices and the message “Matrices not the same size” as parameters.

Your code should resemble the following code example.

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
    }
    else
    {
        throw new MatrixNotCompatibleException
        (matrix1, matrix2, “Matrices not the same size”);
    }
}
```

+   5. If both matrices are the same size, add code that creates a new instance of the Matrix class named newMatrix and initialize it to a matrix with the same size as either of the source matrices.

Your code should resemble the following code example.

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
    }
    else
    {
        throw new MatrixNotCompatibleException
        (matrix1, matrix2, “Matrices not the same size”);
    }
}
```

+   6. Add code to iterate over every item in the first matrix. For each item in the first matrix, calculate the sum of this item and the corresponding item in the second matrix, and store the result in the corresponding position in the newMatrix matrix.

Hint: Use a for loop to iterate over the rows in the first matrix and a nested for loop to iterate over the columns in each row.

Your code should resemble the following code example.