
![](img/57f8685d8b653269d84a489497e4dd61_178_0.png)

## Figure 6-5 Debugging options

As you can see in Figure 6-5, there are a variety of options that allow you to configure debugging. The primary difference between project settings and Options settings is that project settings are for that one project, but Options settings let you change the settings for all projects and have those settings, when applicable, apply to any new projects you create. Therefore, if there are default settings you want on all projects, visit the Options settings to set them first. The options are much too numerous to list here, and many of them deal with advanced scenarios that are out of scope of this book. If you ever have a question about whether a capability is available or if you need to save settings, you should visit the Options window to see if that capability is available. Now that your system is configured for debugging, you can set breakpoints and start the debugging process.

## Setting Breakpoints

Breakpoints are places in your code where you want the program to automatically pause from running, similar to when you push the pause button while watching a movie with your home DVD or Blu-ray player. Once your program hits (stops on) your breakpoint, you will be able to perform debugging tasks, which could be viewing the values of variables at this frozen point in time (program state), evaluating expressions, or editing code and continuing execution. The following discussion shows you how to create and manage breakpoints in your application.

## Creating a Breakpoint

To create a breakpoint, you need to open a project and have a code file open in the editor. A good project choice would be the example application with code from Listing 6-1. In the VS editor, there is a margin on the left side. If you click in this margin, VS will set a breakpoint on the matching code statement. Clicking a statement in code to give it the focus and pressing F9 sets a breakpoint too. You’ll see a red dot in the margin and the matching statement highlighted in red, as shown in Figure 6-6. Note that you may only set a breakpoint on code that actually gets executed at runtime. If you try to select a line of code that does not, such as a namespace name definition, the red dot will not appear and you’ll see a message at the bottom of VS saying, “A breakpoint could not be inserted at this location.”

To ensure VS stops on a breakpoint, the application must be running in debug mode. You can start the program running in debug mode by selecting Debug | Start Debugging, pressing F5, or clicking the Start With Debugging toolbar button (the one with the green arrow). The breakpoint in Figure 6-6 is on the call to GetOrderDiscount in the Main method. When the program hits the breakpoint, the breakpoint line will turn yellow and there will be a yellow arrow on the red dot in the margin. Clicking the Continue button (which is the same green arrow button used to start debugging) or pressing F5 will cause VS to resume execution. Any time you want to stop debugging, select Debug | Stop Debugging, press F5, or click the Stop Debugging toolbar button (small blue square).

![](img/57f8685d8b653269d84a489497e4dd61_179_0.png)

Figure 6-6 A breakpoint

**TIP**

If you write a program that is doing a lot of work, or very little work but is stuck in an endless loop that you inadvertently created, you can pause execution by selecting the blue pair of vertical bars button found to the left of the same screen blue stop button. When you do this, your program stops at whatever line of code it was executing at the moment you selected the pause button. You can then resume from that point. This button works much like the pause button on a remote control or a personal media player.

## Customizing a Breakpoint

The preceding explanation described how to set a location breakpoint, where execution stops on a designated line in code. However, you can make a program stop executing based on various criteria, such as hit count, conditions, and more. To see what else is available, set a location breakpoint and then right-click the dot in the margin to view the context menu. Table 6-1 describes each of the breakpoint options available from the breakpoint context menu.

You can also set a function breakpoint by clicking on the method to break on and selecting Debug | New Breakpoint | Break At Function or pressing CTRL+D, N.

| Option | Meaning |
| :--- | :--- |
| Delete Breakpoint | Removes the breakpoint. |
| Disable/Enable Breakpoint | If you don't want to delete the breakpoint because you'll use it again, you can disable the breakpoint and then enable it later when you want to use it again. |
| Location | This is set when you click in the margin. You can change features of the location through a dialog window. |
| Condition | Allows you to enter an expression that can cause the program to stop if either the expression evaluates to true or the value of a variable has changed. The expression is based on variables in your code. |
| Hit Count | Makes the program break on that line every time, after a number of times the line has executed, when the count is a multiple of a number (i.e., every nth time), or when the number of hits is greater than or equal to a number. |
| Filter | The breakpoint will only be hit (causing execution to pause) for any combination of machine, process, or thread choice that you set. |
| When Hit | Sets a tracepoint that prints a message to the output window. The message is configurable to include output of various system values like function, thread, and more. You can view the message in the Output window by selecting View \| Output Window or pressing CTRL+ALT+O. You also have the option of running a macro when the breakpoint is hit. |
| Edit Labels | You can associate breakpoints with labels to help organize breakpoints into groups. |
| Export | Lets you export breakpoints into an external XML file. |

![](img/57f8685d8b653269d84a489497e4dd61_181_0.png)

Figure 6-7 The Breakpoints window

## Managing Breakpoints

Over time, breakpoints can be set across many locations in your project. You can manage all of these breakpoints in a central location by selecting Debug | Windows | Breakpoints, which will show the window in Figure 6-7.

Much of the functionality of the Breakpoints window has been explained already, except that the toolbar options apply to all of the breakpoints that are currently checked. Clicking a column sorts the contents. The Search box helps you filter breakpoints, and the In Columns box helps focus on what the search applies to. There are export and import buttons on the toolbar that allow you to respectively save and retrieve breakpoints to and from an XML file. Double-clicking any breakpoint takes you to the location in the editor where the breakpoint is set. Right-clicking a breakpoint shows a context menu with options that have already been discussed in this section.

Once you set a breakpoint, you can step through code to see what the execution flow of the program is, as is discussed in the next section.

## Stepping Through Code

Stepping through code is the process of executing one or more lines of code in a controlled manner. At the most granular level, you can step through code line-by-line. While moving line-by-line is often necessary, it could also be cumbersome, so there are ways to step over multiple lines of code, allowing them to silently and quickly execute.

To step through code, open a project, set a breakpoint, and run with debugging until the program hits the breakpoint. At that point in time, you can perform various operations such as step, step over, and step out. Table 6-2 explains the stepping operations that are available. The explanations in the table assume that a breakpoint has been hit with your executing program now paused before performing the step operation.

| Operation | Explanation |
| :--- | :--- |
| Step Over | Executes the code in the current line and moves to the next line of code where it again pauses, waiting for your instruction. Perform a Step Over by selecting Debug \| Step Over, pressing F10, or clicking the Step Over button in the toolbar. You can also right-click and select this option. Most Visual Studio developers will have the F10 shortcut memorized in short order. |
| Step Into Specific | When the current line is on a method call, a Step Into will move control to the first line of the method being called and execution will pause there. Perform the Step Into by selecting Debug \| Step Into, pressing F11, or clicking the Step Into button in the toolbar. F11 is the fastest way for you to do this operation. |
| Step Out | If you're in a method, you can move back to the caller by performing a Step Out operation. Perform a Step Out by selecting Debug \| Step Out, pressing SHIFT+F11, or clicking the Step Out button on the toolbar. Note that no lines of code are skipped inside the function; they still run following your program's logic. Your program will automatically pause at the line of code following this function's return. |
| Run to Cursor | Sometimes you want to execute a block of code and stop at a certain line. You could set another breakpoint and run until you hit the breakpoint. However, a quicker way when you don't want to keep a new breakpoint around is to right-click the line you want to stop at and select Run to Cursor. Again, no lines of code are skipped; the program will merely pause when it gets to the line you placed your cursor on. Optionally, you can click the line to run to and press CTRL+F10. This is particularly useful if you don't feel like stepping through every iteration of a loop. |
| Set Next Statement | You can skip forward and backward through multiple lines of code without executing the skipped code. For example, it's easy to step over a method, only to realize that you really wanted to step into that method. You don't want to restart the application unless you need to. To get back to that line of code so that you can step into the method call, select the yellow arrow in the margin and drag it back up to the method call. Then you can do a Step Into. Alternatively, if you have one or more statements that you don't want to execute, drag the yellow arrow down in the margin to the statement you want to execute next. You won't run any of these statements to resume your debugging session. This technique is also quite handy when you are using the Edit and Continue feature, where you can change your program on the fly, experiment with different coding ideas you may have, and rerun those lines of code instantly. Note that VS does not reset variables back to initial states, so you may have to manually reset values in order to get the results you expect. |

## Table 6-2 Step Operations

A Step Over operation executes the code in the current line and moves to the next. You can perform a Step Over by selecting Debug | Step Over, pressing F10, or clicking the Step Over button in the toolbar.

You now know how to step through code, which is useful. However, the ability to see the values of variables and watch them change is an important skill, which you learn about in the next section.
