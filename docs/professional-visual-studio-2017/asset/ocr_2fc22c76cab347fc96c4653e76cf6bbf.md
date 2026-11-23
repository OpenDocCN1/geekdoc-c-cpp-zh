![](bbox=[0.246, 0.086, 0.752, 0.178])

# FIGURE 30-1

# Breakpoints

The first stage in debugging an application is usually to identify the area causing the error by setting a breakpoint and gradually stepping through the code. Chapter 31, “Debugging with Breakpoints,” covers in detail setting breakpoints and working with the current execution point. Breakpoints are marked in the code window with a red dot in the margin of the page and a colored highlighting of the code itself. When a breakpoint is encountered within a running application, the current execution point is marked with a yellow arrow in the margin, and the actual code is also highlighted in yellow. This marker can be dragged forward and backward to control the order of execution. However, you should do this judiciously because it can impact the behavior of the application.

# DataTips

After hitting a breakpoint, the application is paused, or is in Debug Mode. In this mode, you can retrieve information about current variables simply by hovering your mouse over the variable name. Figure 30-1 shows that the value of the name variable is currently “Kyle Johnson.” This debugging tooltip is commonly referred to as a DataTip, and you can use it not only to view the values of simple types, such as strings and integers, but also to drill down and inspect more complex object types, such as those made up of multiple nested classes.

> NOTE
> DataTips are used to both query and edit the value of a variable.