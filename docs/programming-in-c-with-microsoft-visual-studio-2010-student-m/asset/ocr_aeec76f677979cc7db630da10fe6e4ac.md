# Task 3: Handle the exceptions that the MatrixMultiply method throws

+   1. Open the MainWindow Windows® Presentation Foundation (WPF) window in the Design View window and examine the window.

This window provides the user interface that enables the user to enter the data for the two matrices to be multiplied. The user clicks the Calculate button to calculate and display the result:

+   • In Solution Explorer, in the MatrixMultiplication project, double-click MainWindow.xaml.

+   2. Open the code file for the MainWindow WPF window:

+   • In Solution Explorer, in the MatrixMultiplication project, expand MainWindow.xaml, right-click MainWindow.xaml.cs, and then click View Code.

+   3. In the MainWindow class, locate the ButtonCalculate_Click method. This method runs when the user clicks the Calculate button.

+   4. In the ButtonCalculate_Click method, locate the line of code that invokes the Matrix.MatrixMultiply method, and enclose this line of code in a try/catch block that catches an ArgumentException exception named ex.

Your code should resemble the following code example.

```
...
// Do the multiplication - checking for exceptions
try
{
    result = Matrix.MatrixMultiply(matrix1, matrix2);
}
catch (ArgumentException ex)
{
}
// Show the results
...
```

+   5. In the catch block, add a statement that displays a message box that contains the contents of the Message property of the exception object.

Hint: You can use the MessageBox.Show method to display a message box. Specify the message to display as a string passed in as a parameter to this method.