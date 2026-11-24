+   a. Check that the value in the current column and row of **matrix1** is greater than zero. The cell and row variables contain the column and row that you should examine.

+   b. Throw an **ArgumentException** exception if the value is not greater than zero. The exception should contain the message “Matrix1 contains an invalid entry in cell[x, y]” where x and y are the column and row values of the cell.

Hint: Use the **String.Format** method to construct the exception message.

+   3. Add another block of code to check that the value in the current column and row of **matrix2** is greater than zero. If it is not, throw an **ArgumentException** exception with the message “Matrix2 contains an invalid entry in cell[x, y].” The column and cell variables contain the column and row that you should examine.

# Task 3: Handle the exceptions that the MatrixMultiply method throws

+   1. Open the MainWindow WPF window in the Design View window and examine the window.
+   
+   This window provides the user interface that enables the user to enter the data for the two matrices to be multiplied. The user clicks the **Calculate** button to calculate and display the result.

+   2. Open the code file for the MainWindow WPF window.

+   3. In the **MainWindow** class, locate the **ButtonCalculate_Click** method. This method runs when the user clicks the **Calculate** button.

+   4. In the **ButtonCalculate_Click** method, locate the line of code that invokes the **Matrix MatrixMultiply** method, and enclose this line of code in a try/catch block that catches an **ArgumentException** exception named ex.

+   5. In the catch block, add a statement that displays a message box that contains the contents of the **Message** property of the exception object.

Hint: You can use the **MessageBox.Show** method to display a message box. Specify the message to display as a string passed in as a parameter to this method.

+   6. Build the solution and correct any errors.