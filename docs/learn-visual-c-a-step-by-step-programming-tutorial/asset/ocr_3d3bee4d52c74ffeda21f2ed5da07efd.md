option. A watch window can be viewed using the dropdown button on the debug toolbar or select the Debug menu option, choose Windows, then Watch, then one of four available watch windows.

# Watch Window Example:

+   1. Make sure there is still a breakpoint on the xCount += 1 line in the btnMethod1 Click event. Run the program and click the Method 1 button. The program will stop at the desired line. Open a watch window. Right-click on the xCount variable and select Add Watch. Do the same for the ySum variable. You should now see:

| Name | Value | Type |
| :--- | :--- | :--- |
| xCount | 0 | int |
| ySum | 0 | int |

The current value of xCount and ySum are seen. They are both zero. Continue running the application (click Continue button or press <F5>), watching xCount and ySum change with each loop execution.

+   2. When the form reappears, click Method 2. Then, click Method 1 again. The program will again stop at the marked line. The values of xCount and ySum should have changed significantly with the new values added when the btnMethod2 Click event was executed.

The two watch variables can be deleted by right-clicking the variable name in the watch window and selecting Delete Watch. Again, you can only do this in break mode.

# Viewing Variables in the Autos Window:

The autos window combines features of the locals and watch windows. This window displays values of all local and form level variables for the current method. As program control moves from one method to another, the autos window adapts to the new variable set. The autos window can only be accessed in break mode. The auto window can be viewed using the dropdown button on the debug toolbar or select the Debug menu option, choose Windows, then Autos.

# Autos Window Example:

+   1. Set breakpoints on the xCount += 1 lines in both the btnMethod1 Click event and the btnMethod2 Click event. Run the program and click the Method 1 button. The program will stop at the desired line. View the autos window, click on the + next to the keyword this and you should see:

| Name | Value | Type |
| :--- | :--- | :--- |
| this | [Example_7_9frmDebugging, Text: Debugging Example] | Example |
| x1 | | int |
| xCount | 0 | int |
| y1 | 0 | int |

All the variables used in this method (local and form level scope) are seen. Continue running the application (click Continue button or press <F5>), watching the values change with each loop execution.

+   2. Eventually, the application form will reappear. When it does, click the Method 2 button. The program