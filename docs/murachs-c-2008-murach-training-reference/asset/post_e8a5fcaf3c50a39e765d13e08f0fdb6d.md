
## How to use breakpoints

Although you can enter break mode when you encounter an exception, you can also set a breakpoint to enter break mode at the statement of your choice. Breakpoints are particularly useful for determining the cause of logical errors. A logical error is an error that causes an application to produce inaccurate results without throwing an exception.

Figure 11-3 reviews the techniques for setting and clearing breakpoints that you learned in chapter 5. When you run an application after setting a breakpoint, it will enter break mode when it reaches the breakpoint but before the statement at the breakpoint is executed. At that point, you can use the debugging tools described in this chapter to check the state of the application. When you’re ready to continue, you can press F5 or click on the Continue button, or you can use the Step commands described in the next figure.

For some applications, you may want to set more than one breakpoint. You can do that either before you begin the execution of the application or while the application is in break mode. Then, when the application is run, it will stop at the first breakpoint. And when you continue execution, the application will run up to the next breakpoint.

Once you set a breakpoint, it remains until you remove it. In fact, it remains even after you close the project. If you want to remove a breakpoint, you can use one of the techniques presented in this figure. You can also temporarily disable all breakpoints as described here.

You can also work with breakpoints from the Breakpoints window. For example, you can disable a breakpoint by removing the check mark in front of the breakpoint. Then, the breakpoint remains in the Breakpoints window, but it is disabled until you enable it again. To disable or enable all breakpoints, you can use the Disable All Breakpoints/Enable All Breakpoints button that’s available from the Breakpoints window. Similarly, you can use the Delete All Breakpoints button to remove all breakpoints.

## The Future Value application with a breakpoint

![](img/d01353d46586237b3644ce924377c2d1_330_0.png)

## How to set and clear breakpoints

- To set a breakpoint, click in the margin indicator bar to the left of a statement. Or, press the F9 key to set a breakpoint at the insertion point. You can set a breakpoint before you run an application or while the application is in break mode.
- To remove a breakpoint, use either technique for setting a breakpoint. To remove all breakpoints at once, use the Debug->Delete All Breakpoints command.
- To disable all breakpoints, use the Debug->Disable All Breakpoints command. To enable all breakpoints, use the Debug->Enable All Breakpoints command.

### Description

- You can set a breakpoint only on a line that contains an executable statement. You can’t set breakpoints on blank lines or comments.
- When Visual Studio encounters a breakpoint, it enters break mode before it executes the statement that contains the breakpoint.
- The current breakpoints are displayed in the Breakpoints window. This window is most useful for enabling and disabling existing breakpoints, but you can also use it to add, modify, move, and delete breakpoints.

## How to control the execution of an application

Once you're in break mode, you can use a variety of commands to control the execution of the application. These commands are summarized in figure 11-4. Most of these commands are available from the Debug menu or the Debug toolbar, but a couple of them are available only from the shortcut menu for the Code Editor. You can also use shortcut keys to execute some of these commands.

To step through an application one statement at a time, you use the Step Into command. Then, the application enters break mode before each statement is executed so you can test the values of properties and variables and perform other debugging functions. If a statement calls another method, the Step Into command causes the application to execute each statement of the called method. The Step Over command works similarly except that the statements in called methods are executed without interruption (they are “stepped over”).

You can use either of these commands to start application execution or to restart execution when an application is in break mode. If you use them to start the execution of a typical form class, though, you first step through some of the code that has been generated for the form. As a result, you normally use these commands after a breakpoint has been reached.

If you use the Step Into command to enter a method, you can use the Step Out command to execute the remaining statements in the method without interruption. After that, the application enters break mode before the next statement in the calling method is executed.

To skip code that you know is working properly, you can use the Run To Cursor or Set Next Statement command. You can also use the Set Next Statement command to rerun lines of code that were executed before an exception occurred. And if you’ve been working in the Code Editor and have forgotten where the next statement to be executed is, you can use the Show Next Statement command to move to it.

## Commands in the Debug menu and toolbar

| Command | Toolbar | Keyboard | Description |
| :--- | :--- | :--- | :--- |
| Start/Continue | | F5 | Start or continue execution of the application. |
| Break All | | Ctrl+Alt+Break | Suspend execution of the application. |
| Stop Debugging | | Shift+F5 | Stop debugging and end execution of the application. |
| Restart | | Ctrl+Shift+F5 | Restart the entire application. |
| Show Next Statement | | | Display the next statement to be executed. Also available from the shortcut menu for the Code Editor. |
| Step Into | | F11 | Execute one statement at a time. |
| Step Over | | F10 | Execute one statement at a time except for called methods. |
| Step Out | | Shift+F11 | Execute the remaining lines in the current method. |

## Commands in the Code Editor's shortcut menu

| Command | Description |
| :--- | :--- |
| Run to Cursor | Execute the application until it reaches the statement that contains the insertion point. |
| Set Next Statement | Set the statement that contains the insertion point as the next statement to be executed. |

### Description

- If you use the Step Into or Step Over command to start the execution of an application, Visual Studio will enter break mode before it executes the first statement in the application. If you use the Run to Cursor command, Visual Studio will enter break mode when it reaches the statement that contains the insertion point.
- Once the application enters break mode, you can use the Step Into, Step Over, Step Out, and Run To Cursor commands to execute one or more statements.
- To alter the normal execution sequence of the application, you can use the Set Next Statement command. Just place the insertion point in the statement you want to execute next, issue this command, and click on the Continue button.
- To enter break mode when you need to stop the execution of an application, you can use the Break All command.

## How to use the debugging windows

Now that you know how to work with break mode, you’re ready to learn how to use the primary debugging windows. These windows include the Locals window, the Autos window, the Watch windows, the Immediate window, the Call Stack window, and the Output window.

### How to use the Locals window to monitor variables

If you need to see the values of several variables used in the same area of an application, you can do that using the Locals window as shown in figure 11-5. By default, this window is displayed in the group of windows in the lower left corner of Visual Studio when an application enters break mode. If it isn’t, you can display it as described in this figure.

The Locals window displays information about the variables that are in the current scope. In this figure, for example, the Locals window shows the five variables that are in the scope of the for loop in the CalculateFutureValue method. In addition, it shows the this keyword that includes information about the current form.

Whenever a variable contains other variables, the Locals window displays a plus sign (+) to the left of the variable. To drill down through this information, you can click the plus sign to expand the entry. In this figure, for example, you can click the plus sign to the left of the this keyword to view information about the current form. That includes information about all of the properties for the form and all of the properties for each control on the form.

Besides displaying the values of variables, you can use the Locals windows to change these values. To do that, you double-click on the value you want to change and enter a new value. Then, you can continue the execution of the application.

### How to use the Autos window to monitor variables

If you want to limit the number of variables that are displayed, you can use the Autos window instead of the Locals window. This window works similarly to the Locals window, except it only displays information about the variables used in the current statement and the previous statement. As a result, it doesn’t display as many variables, especially if the current block of code has a large number of variables within scope. Like the Locals window, this window is displayed by default when an application enters break mode.
