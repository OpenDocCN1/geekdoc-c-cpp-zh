# Figure 3-44 runner1TextBox.Text property contents revealed

```
// Get the times entered by the user.
runner1 = double.Parse(runner1TextBox.Text);
runner2 = double.Parse(runner2TextBox.Text); runner1TextBox.Text [Q - "25" =>
runner3 = double.Parse(runner3TextBox.Text);
```

shows the result of hovering the mouse pointer over the expression runner1TextBox.Text in the highlighted line. The box indicates that the property is currently set to “25.”

**Step 11:** Now, hover the mouse pointer over the variable name runner1. A box appears indicating that the variable is set to 0. Because the highlighted statement has not yet executed, no value has been assigned to this variable.

**Step 12:** You may also examine the contents of variables with the Autos, Locals, and Watch windows. (The Immediate window is beyond the scope of this chapter.) A description of each window follows:

+   * **The Autos window** displays a list of the variables appearing in the current statement, the three statements before, and the three statements after the current statement. The current value and the data type of each variable are also displayed.
+   * **The Immediate window** allows you to type debugging commands using the keyboard. This window is generally used by advanced programmers.
+   * **The Locals window** displays a list of all the variables in the current procedure. The current value and the data type of each variable are also displayed.
+   * **The Watch window** allows you to add the names of variables you want to watch. This window displays only the variables you have added. Visual Studio lets you open multiple Watch windows.

You can open any of these windows by clicking Debug on the menu bar, then selecting Windows, and then selecting the window that you want to open. Use this technique to open the Locals window now. The Locals window should appear, similar to Figure 3-45.

# Figure 3-45 Locals window displayed

| Name | Value | Type |
| :--- | :--- | :--- |
| sender | (Text = "Calculate Average") | System.EventArgs... |
| e | (X = 24, Y = 24, Button = Left) | System.EventArgs... |
| runner1 | 0 | double |
| runner2 | 0 | double |
| runner3 | 0 | double |
| average | 0 | double |

**Step 13:** Now you are ready to single-step through each statement in the event handler. To do this, use the Step Into command. (The Step Over command, which is similar to Step Into, is covered in Chapter 6.) You activate the Step Into command by one of the following methods:

+   * Press the [key] key.
+   * Click Debug on the menu bar, and then select Step Into from the Debug menu.