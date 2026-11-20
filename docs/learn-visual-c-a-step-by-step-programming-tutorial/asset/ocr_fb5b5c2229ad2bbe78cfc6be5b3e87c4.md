will stop at the desired line in that method and you will see:

| Name | Value | Type |
|---|---|---|
| this | {Example_7_9.frmDebugging.Text: Debugging Example} | Example |
| x | -10 | int |
| xCount | 21 | int |
| y2 | 50 | int |

which are current values for the local and form level scope variables in this method. Continue running, watching the values change. Stop the example whenever you want. Remove all breakpoints.

# Call Stack Window:

General methods can be called from many places in an application. That's the idea of using a general method! If an error occurs in such a method, it is helpful to know which method was calling it. While in break mode, the Call Stack window will provide will display all active methods, that is those that have not been exited. The call stack window provides a road map of how you got to the point you are in the code. The call stack window can be viewed using the dropdown button on the debug toolbar or select the Debug menu option, choose Windows, then Call Stack.

# Call Stack Window Example:

+   1. Set a breakpoint on the value = 0.1 * X ^ 2 line in the general method (fcn). Run the application. Click Method 1. The program will break at the marked line. Open the call stack window and you will see:

| Name | La |
|---|---|
| Example 7-9.exe!Example_7_9.frmDebugging.fcn(Int x) Line 35 | C# |
| Example 7-9.exe!Example_7_9.frmDebugging.btnMethod1_Click(object sender, System.EventArgs e) | C# |
| [External Code] | |
| Example 7-9.exe!Example_7_9.Program.Main() Line 17 | C# |
| [External Code] | |

The information of use to use is the top two lines. These lines tell us we are in fcn method and it was called by the btnMethod1_Click method on a form named frmDebug. This would be very useful information if there were an error occurring in the method.

+   2. Keep running the application until the form appears again. Click Method 2 and view the call stack window. You should now be able to see the method has been called by btnMethod2_Click.

# Single Stepping (Step Into) An Application:

A powerful feature of the Visual C# debugger is the ability to manually control execution of the code in your application. The Step Into option lets you execute your program one line at a time. It lets you watch how variables choosing the Step Into option in the Debug menu, or by clicking the Step Into button on the toolbar:

You may choose to step through several lines at a time by using Run To Cursor option. With this option, click on a line below your current point of execution. Then, right-click the desired line and choose Run