![](bbox=[0.3, 0.07, 0.7, 0.3])

FIGURE 10.25 You can use the Edit Breakpoint Labels dialog box to label breakpoints to make them easier to find and work with as a group.

You can work with the breakpoint labels inside the Breakpoints window. You can sort the list by the Labels column, as shown in Figure 10.26. In addition, you can use the Search feature to find breakpoints based on keywords contained in the labels.

![](bbox=[0.12, 0.42, 0.88, 0.61])

FIGURE 10.26 You can sort or search breakpoints based on their labels.

# ## Breakpoint Conditions and Actions

Often, setting a simple breakpoint is not sufficient (or efficient). For instance, if you are looking for a particular condition to be true in your code (a condition that seems to be causing an exception), you would prefer to break based on that condition. This saves the time of constantly breaking into a function only to examine a few data points and determine that you have not hit your condition. You might also want to set an action to execute should the breakpoint be hit (such as logging information to the Output window). The BreakPoint Settings dialog allows you to set breakpoint conditions and actions.

# ## Setting a Breakpoint Condition

A breakpoint condition enables you to break into the debugger or perform an action when a specific condition either is evaluated as true or has changed. Often, you know that the bug you are working on occurs only based on a very specific condition. Breakpoint conditions are the perfect answer for troubleshooting an intermittent bug.