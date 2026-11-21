holding a character code and returns the corresponding character. So, for example, if digitCode has the value 54, Convert.ToChar(digitCode) returns the character '6'.

To summarize, the first four statements in the do loop have determined the character representing the least-significant (rightmost) octal digit corresponding to the number the user typed in. The next task is to prepend this digit to the string being output, like this:

```
current = digit + current;
```

The next statement inside the do loop is this:

```
steps.Text += current + "\n";
```

This statement adds to the Steps text box the string containing the digits produced so far for the octal representation of the number. It also appends a newline character so that each stage of the conversion appears on a separate line in the text box.

Finally, the condition in the while clause at the end of the loop is evaluated:

```
while (amount != 0)
```

Because the value of amount is not yet 0, the loop performs another iteration.

In the final exercise, you will use the Visual Studio 2010 debugger to step through the previous do statement to help you understand how it works.

# Step through the do statement

+   1. In the Code and Text Editor window displaying the MainWindow.xaml.cs file, move the cursor to the first statement of the showStepsClick method:
+   
+   int amount = int.Parse(number.Text);

+   2. Right-click anywhere in the first statement, and then click Run To Cursor.

+   3. When the form appears, type 999 in the upper text box and then click Show Steps.
+   
+   The program stops, and you are placed in Visual Studio 2010 debug mode. A yellow arrow in the left margin of the Code and Text Editor window indicates the current statement.

+   4. Display the Debug toolbar if it is not visible. (On the View menu, point to Toolbars, and then click Debug.)

+   5. If you are using Visual Studio 2010 Professional or Visual Studio 2010 Standard, on the Debug toolbar, click the Breakpoints drop-down arrow.
+   
+   If you are using Visual C# 2010 Express, on the Debug toolbar, click the Output drop-down arrow.