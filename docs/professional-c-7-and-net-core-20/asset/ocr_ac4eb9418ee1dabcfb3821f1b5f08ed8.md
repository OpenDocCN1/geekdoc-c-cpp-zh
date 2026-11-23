# Setting Breakpoints

You can set breakpoints from Visual Studio on any line of your code that is executed. The simplest way is to click the line in the code editor, within the shaded area near the far left of the document window (or press the F9 key when the appropriate line is selected). This sets up a breakpoint on that line, which pauses execution and transfers control to the debugger as soon as that line is reached in the execution process. A breakpoint is indicated by a red circle to the left of the line in the code editor. Visual Studio also highlights the breakpoint by displaying the text and background in a different color. Clicking the circle again removes the breakpoint.

If breaking every time at a particular line is not adequate for your problem, you can also set conditional breakpoints. To do this, select Debug ➤ Windows ➤ Breakpoints. This brings up a dialog that requests details about the breakpoint you want to set. When you click the Settings of a breakpoint (see Figure 18-42), you can do the following:

+   - Specify conditions—for example, you can specify to hit the breakpoint only if a conditional expression returns true. You can also specify a hit count to break a loop that has been passed a certain number of times.
+   - Set actions to log a message to the Output Window and continue execution.

With this dialog you also have the option to export and import breakpoint settings, which is useful for working with different breakpoint arrangements depending on what scenario you want to debug into, and to store the debug settings.

![](bbox=[0.152, 0.444, 0.859, 0.613])

FIGURE 18-42

# Using Data Tips and Debugger Visualizers

After a breakpoint has been hit, you will usually want to investigate the values of variables. The simplest way to do this is to hover the mouse cursor over the name of the variable in the code editor. This causes a little data tip box (shown in Figure 18-43) that shows the value of that variable to pop up, which can also be expanded for greater detail.

Some of the values shown in the data tip offer a magnifying glass. Clicking this magnifying glass provides one or more options to use a debugger visualizer—depending on the type. Figure 18-44 shows the JSON Visualizer, which displays JSON content. Several other visualizers are available as well, such as HTML, XML, and Text visualizers.