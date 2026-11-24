# Task 1: Open the starter project

Note: Perform this task only if you have not been able to complete Exercise 1. If you have defined the Matrix and MatrixNotCompatibleException types successfully, proceed directly to Task 2: Add an addition operator to the Matrix class.

+   Open the Module10 solution in the E:\Labfiles\Lab 10\Lab C\Ex2\Starter folder.

# Task 2: Add an addition operator to the Matrix class

+   1. In Visual Studio, review the task list.

+   2. Open the Matrix.cs file.

+   3. Replace the comment TODO Add an addition operator to the Matrix class with an overload of the + operator that takes two Matrix objects as parameters and returns an instance of the Matrix class.

+   4. Add code to the + operator to check that each of the matrices are the same size (the Matrix class only supports square matrices, so you only need to check one dimension of the matrix). If they are not the same size, throw a new MatrixNotCompatibleException exception, by using the matrices and the message "Matrices not the same size" as parameters.

+   5. If both matrices are the same size, add code that creates a new instance of the Matrix class named newMatrix and initialize it to a matrix with the same size as either of the source matrices.

+   6. Add code to iterate over every item in the first matrix. For each item in the first matrix, calculate the sum of this item and the corresponding item in the second matrix, and store the result in the corresponding position in the newMatrix matrix.

Hint: Use a for loop to iterate over the rows in the first matrix and a nested for loop to iterate over the columns in each row.

+   7. After the code that calculates the values for the newMatrix object, add a statement that returns the newMatrix object as the result of the + operator.

+   8. Build the solution and correct any errors.