# # How to work in break mode

Figure 5-7 shows the Order page in break mode. In this mode, the next statement to be executed is highlighted. Then, you can use the debugging information that's available to try to determine the cause of an exception or a logical error.

A great way to get information about what your code is doing is to use *data tips*. A data tip displays the current value of a variable or property when you hover the mouse pointer over it. You can also see the values of the members of an array, structure, or object by placing the mouse pointer over the arrowhead in a data tip.

For example, this figure shows a data tip for a CartItem object, which displays its Product and Quantity properties. Since the mouse pointer is over the arrowhead for the Product property, its member values are visible. You can see all this information, just by hovering the mouse pointer over variables and properties. When you move the mouse, the data tip disappears. However, you can keep it open by clicking on the pin icon to the right of a data tip.

Another way to get information about what your code is doing is to use *performance tips*, or PerfTips. A PerfTip displays to the right of the last statement to be executed, and it shows you how many milliseconds elapsed during the previous step. If you click on a PerfTip, it will take you to the Diagnostic Tools window that you'll learn about later in this chapter.

You can also see the values of variables and properties in the debugging windows in the bottom of the Visual Studio window. For example, the Locals window is visible in this figure. You'll learn more about the Locals window and some of the other debugging windows in a minute.

Once you're in break mode, you can use a variety of commands to control the execution of the application. The commands that are available from the Debug menu or the Debug toolbar are summarized in the table in this figure. You can also use shortcut keys to start these commands.

To execute the statements of an application one at a time, you use the Step Into command. Each time you use this command, the application executes the next statement, then returns to break mode so you can check the values of properties and variables and perform other debugging functions. The Step Over command is similar to the Step Into command, but it executes the statements in called methods without interruption (they are “stepped over”).

The Step Out command executes the remaining statements in a method without interruption. When the method finishes, the application enters break mode before the next statement in the calling method is executed.

If your application gets caught in a processing loop so it keeps executing indefinitely without generating a page, you can force it into break mode by choosing the Debug→Break All command. This command lets you enter break mode any time during the execution of an application.