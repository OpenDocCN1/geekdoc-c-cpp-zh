# Setting Tracepoints

A tracepoint is a special kind of breakpoint that has a custom action associated with it. You create a tracepoint by right-clicking the line of code where you want the tracepoint to be set and selecting the Breakpoint + Insert Tracepoint menu item from the pop-up. Try this with line 17 of the program. You'll see the dialog window shown in Figure 11-3.

![](bbox=[0.52, 0.1, 0.93, 0.37])

FIGURE 11-3

As you see, the tracepoint action can be to print a message and/or run a macro, and you can choose whether execution stops or continues at the tracepoint. The presence of a tracepoint on a source code line where execution does not stop is indicated by a red diamond-shaped glyph. The dialog text explains how to specify the message to be printed. For instance, you could print the name of the current function and the value of pnumber by specifying the following in the text box:

```
$FUNCTION, The value of pnumber is {pnumber}
```

The output produced by this when the tracepoint is reached is displayed in the Output pane in the Visual Studio application window.

When you check the Run a macro: checkbox, you'll be able to choose from a long list of standard macros that are available.

# Starting Debugging

There are five ways of starting your application in debug mode from the options on the Debug menu, as shown in Figure 11-4:

+   1. The Start Debugging option (also available from a button on the Debug toolbar) simply executes a program up to the first breakpoint (if any) where execution will halt. After you've examined all you need to at a breakpoint, selecting the same menu item or toolbar button again will continue execution up to the next breakpoint. In this way, you can move through a program from breakpoint to breakpoint, and at each halt in execution have a look at critical variables, changing their values if you need to. If there are no breakpoints, starting the debugger in this way executes the entire program without stopping. Of course, just

![](bbox=[0.69, 0.64, 0.93, 0.87])

FIGURE 11-4