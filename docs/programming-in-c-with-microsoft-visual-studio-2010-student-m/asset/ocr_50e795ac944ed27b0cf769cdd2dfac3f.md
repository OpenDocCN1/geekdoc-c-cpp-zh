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

+   4. Inside the try block, add a checked block around the line of code that performs the multiplication arithmetic.
+   
+   Your code should resemble the following code example.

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

+   5. Build the solution and correct any errors:
+   
+   * On the Build menu, click Build Solution.

# Task 3: Test the application

+   1. Start the application:
+   
+   * On the Debug menu, click Start Debugging.

+   2. Click Multiply. Verify that the application now displays a message informing you that the arithmetic operation resulted in an overflow.

+   3. Click OK, close the MainWindow window, and then return to Visual Studio.

+   4. Close Visual Studio.