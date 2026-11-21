# The Future Value application in break mode

![](bbox=[0.15, 0.103, 0.835, 0.513])

# Four ways to enter break mode

+   - Force an unhandled exception to be thrown.
+   - Set a breakpoint and run the application.
+   - Choose the Debug→Step Into command or press F11 to begin debugging at the first line of the application.
+   - Choose the Debug→Break All command or press Ctrl+Alt+Break while the application is executing.

# Description

+   - If an unhandled exception occurs, Visual Studio enters *break mode*, displays the Exception Assistant, and highlights the statement that was executing when the exception occurred. Then, you can use the Exception Assistant and the debugging windows to determine the cause of the exception.
+   - The *Edit and Continue feature* lets you make changes to the code while in break mode and continue running the application with the changes in force.
+   - To exit break mode and end the application, click on the Stop Debugging button in the Debug toolbar or use the Debug→Stop Debugging command.

Figure 11-2 How to work in break mode