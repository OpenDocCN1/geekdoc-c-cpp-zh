
Your code should resemble the following code example.

```
...
catch (ArgumentException ex)
{
    MessageBox.Show(ex.Message);
}
...
```

- 6. Build the solution and correct any errors:
  - On the Build menu, click Build Solution.

- 7. Start the application without debugging:
  - On the Debug menu, click Start Without Debugging.

- 8. In the MainWindow window, in the first drop-down list box, select Matrix 1: 2 Columns, in the second drop-down list box, select Matrix 1: 2 Rows, and then in the third drop-down list box, select Matrix 2: 2 Columns. This creates a pair of 2 × 2 matrices initialized with zeroes.

- 9. Enter some non-negative values in the cells in both matrices, and then click Calculate.

Verify that the result is calculated and displayed, and that no exceptions occur.

- 10. Enter one or more negative values in the cells in either matrix, and then click Calculate again.

Verify that the appropriate exception message is displayed, and that it identifies the matrix and cell that is in error.

- 11. Close the MainWindow window and return to Visual Studio.

The application throws and catches exceptions, so you need to test that the application functions as expected. Although you can test for negative data points by using the application interface, the user interface does not let you create arrays of different dimensions. Therefore, you have been provided with unit test cases that will invoke the MatrixMultiply method with data that will cause exceptions. These tests have already been created; you will just run them to verify that your code works as expected.

## Task 4: Implement test cases and test the application

- 1. In the Matrix Unit Test Project, open the MatrixTest class, and then examine the MatrixMultiplyTest1 method.

The MatrixMultiplyTest1 method creates four matrices: matrix1, matrix2, expected, and actual. The matrix1 and matrix2 matrices are the input matrices that are passed to the MatrixMultiply method during the test. The expected matrix contains the expected result of the matrix multiplication, and the actual matrix stores the result of the MatrixMultiply method call. The method invokes the MatrixMultiply method before using a series of Assert statements to verify that the expected and actual matrices are identical.

This test method is complete and requires no further work:

- In Solution Explorer, expand the Solution Items folder, expand Matrix Unit Test Project, expand Test References, and then double-click MatrixTest.cs.

- 2. Examine the MatrixMultiplyTest2 method.

This method creates two compatible matrices, but matrix2 contains a negative value. This should cause the MatrixMultiply method to throw an exception.

The MatrixMultiplyTest2 method is prefixed with the ExpectedException attribute, indicating that the test method expects to cause an ArgumentException exception. If the test does not cause this exception, it will fail.

- 3. Examine the MatrixMultiplyTest3 method.

This method creates two incompatible matrices and passes them to the MatrixMultiply method, which should throw an ArgumentException as a result. Again, the method is prefixed with the ExpectedException attribute, indicating that the test will fail if this exception is not thrown.

- 4. Run all tests in the solution, and verify that all tests execute correctly:
  - a. On the Build menu, click Build Solution.
  - b. On the Test menu, point to Run, and then click All Tests in Solution.
  - c. Wait for the tests to run, and then in the Test Results window, verify that all tests passed.

## Exercise 3: Checking for Numeric Overflow

### Task 1: Open the IntegerOverflow solution

- 1. Open the IntegerOverflow solution in the E:\Labfiles\Lab 4\Ex3\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\Labfiles\Lab 4\Ex3\Starter folder, click IntegerOverflow.sln, and then click Open.

- 2. Run the application, and then click Multiply. Observe the result that is displayed and note that it is incorrect.

The application multiplies 2147483647 by 2, and displays the result –2. This is because the multiplication causes an integer numeric overflow. By default, overflow errors of this nature do not cause an exception. However, in many situations, it is better to catch the overflow error than to let an application proceed with incorrect data:

- a. On the Debug menu, click Start Debugging.
- b. In the MainWindow window, click Multiply.

- 3. In Visual Studio, on the Debug menu, click Stop Debugging.

### Task 2: Add a checked block

- 1. In Solution Explorer, open the MainWindow.xaml.cs file:
  - In Solution Explorer, in the IntegerMultiplySolution solution, expand MainWindow.xaml, right-click MainWindow.xaml.cs, and then click View Code.

- 2. Locate the DoMultiply_Click method.

This method runs when the user clicks the Multiply button.

- 3. Remove the TODO - Place the multiplication in a checked block comment. Add a try/catch block around the line of code that performs the multiplication operation, and then catch the OverflowException exception.

Your code should resemble the following code example.

```
...
   return;
}
try
{
    labelAnswer.Content = (x * y).ToString();
}
catch (OverflowException ex)
{
    MessageBox.Show(ex.Message);
}
...
```

- 4. Inside the try block, add a checked block around the line of code that performs the multiplication arithmetic.

Your code should resemble the following code example.

```
...
try
{
    checked
    {
        labelAnswer.Content = (x * y).ToString();
    }
}
catch (Exception ex)
...
```

- 5. Build the solution and correct any errors:
  - On the Build menu, click Build Solution.

### Task 3: Test the application

- 1. Start the application:
  - On the Debug menu, click Start Debugging.

- 2. Click Multiply. Verify that the application now displays a message informing you that the arithmetic operation resulted in an overflow.

- 3. Click OK, close the MainWindow window, and then return to Visual Studio.

- 4. Close Visual Studio.

## Reading and Writing Files

### Lab 5: Reading and Writing Files

### Exercise 1: Building a Simple File Editor

### Task 1: Open the SimpleEditor project

- 1. Log on to the 10266a-GEN-DEV virtual machine as Student with the password Pa$$w0rd.

- 2. Open Microsoft® Visual Studio® 2010:
  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

- 3. Open the SimpleEditor solution in the E:\Labfiles\Lab 5\Ex1\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\Labfiles\Lab 5\Ex1\Starter folder, click SimpleEditor.sln, and then click Open.

### Task 2: Display a dialog box to accept a file name from the user

- 1. Display the MainWindow.xaml window:
  - In Solution Explorer, expand the FileEditor project, and then double-click MainWindow.xaml.

The MainWindow window implements a very simple text editor. The main part of the window contains a text box that a user can use to display and edit text. The Open button enables the user to open a file, and the Save button enables the user to save the changes to the text back to a file. You will add the code that implements the logic for these two buttons.

- 2. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

- 3. Locate the task TODO - Implement a method to get the file name. Double-click this task.

This task is located in the MainWindow.xaml.cs class file.

- 4. Delete the comment, and then define a new private method named GetFileName that accepts no parameters and returns a string value that holds the file name that the user specified.

Your code should resemble the following code example.

```
...
private string GetFileName()
{
}
...
```

- 5. In the method body, declare a new string member named fname, and then initialize it with the String.Empty value.

Your code should resemble the following code example.

```
...
private string GetFileName()
{
    string fname = String.Empty;
}
...
```

- 6. At the end of the collection of using statements at the top of the file, add a statement to bring the Microsoft.Win32 namespace into scope.

Your code should resemble the following code example.

```
...
using System.Windows.Shapes;
using Microsoft.Win32;
...
```

- 7. In the GetFileName method, after the statement that declares the fname variable, add code to the method to perform the following actions:

  - a. Create a new instance of the OpenFileDialog dialog box, named openFileDlg.
  - b. Set the InitialDirectory property of openFileDlg to point to the E:\Labfiles\Lab 5\Ex1\Starter folder.
