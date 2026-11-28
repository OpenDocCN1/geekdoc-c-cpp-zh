When you activate the Step Into command, the highlighted statement is executed. Press the [key] key now. Look at the Watch window and notice that the runner1 variable is now set to 25. Also notice that the next line of code is now highlighted.

+   Step 14: Press the [key] key two more times. The variables runner1, runner2, and runner3 should display values of 25 in the Locals window.

+   Step 15: The following statement, which is supposed to calculate the average of the three scores, is now highlighted:
+   `average = runner1 + runner2 + runner3 / 3.0;`
+   After this statement executes, the average of the three numbers should display next to average. Press [key] to execute the statement.

+   Step 16: Notice that the Locals window now reports that average holds the value 58.333333333333336. This is not the correct value, so there must be a problem with the math statement that just executed. Can you find it? The math statement does not calculate the correct value because the division operation takes place before any of the addition operations. You must correct the statement by inserting a set of parentheses.
+   From the menu, select Debug, and then click Stop Debugging to halt the application. In the Code window, insert a set of parentheses into the math statement so it appears as follows:
+   `average = (runner1 + runner2 + runner3) / 3.0;`

+   Step 17: Next, you will clear the breakpoint so the application will not pause again when it reaches that line of code. To clear the breakpoint, use one of the following methods:
+   • Click the mouse on the breakpoint dot in the left margin of the code editor.
+   • Press [key] + [key].
+   • Select Delete All Breakpoints from the menu bar, and then select Delete All Breakpoints from the Debug menu.

+   Step 18: Run the application again. Enter 25 as each runner's time, and then click the Calculate Average button. This time the correct average, 25.0, is displayed.

+   Step 19: Click the Exit button to stop the application.

# Debugging Commands in the Toolbar

Visual Studio provides a toolbar for debugging commands, shown in Figure 3-46.

# Figure 3-46 Debug toolbar commands

![](bbox=[0.2, 0.78, 0.85, 0.94])