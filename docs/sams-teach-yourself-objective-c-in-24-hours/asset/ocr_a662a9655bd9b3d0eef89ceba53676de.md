The implementation file compiles cleanly and runs without the header file, as shown in Figure 8.2.

![](bbox=[0.05, 0.17, 0.88, 0.5])

# FIGURE 8.2 Use the id instance variable in an implementation file.

Note that the only line of code that has been added to this file is line 18. All of the other code was created by Xcode as part of the template.

In Figure 8.2, two breakpoints have been set. You do this by clicking in the gutter on the line of code where you want to break. In this case, execution stops just before line 18, and again just after it. The reason for these breakpoints is so that you can inspect the object that has been created with the debugger.

# What Happens When Execution Stops

When you run the app, execution stops at the first breakpoint (notice a small green arrow on the current line just to the right of the breakpoint itself). The debugger can be shown at the bottom of the workspace window with View, Debug Area, Show Debug Area or with the button at the top right of the workspace window. Within the debug area, you can use the buttons at the top right to display the console at the right, variables at the left of the debug area, or both. In Figure 8.2, only the variables are shown.