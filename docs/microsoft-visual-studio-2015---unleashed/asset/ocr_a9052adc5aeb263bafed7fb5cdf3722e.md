# Controlling the Flow of Running Code

When a program is run within the IDE, it continues along its path of execution through the code base until it hits a breakpoint or `Stop` statement, is paused manually, or terminates either by reaching the end of its code path or by being manually stopped.

**Tip**

The DVR-like controls and their shortcut keys (available under the Debug menu or on the Debug toolbar) are, by far, the easiest way to start, pause, or stop code within the IDE.

When a breakpoint is hit, the code editor visually indicates the line of code where execution has paused. Figure 6.25 shows a slightly modified version of the "Hello, World!" program, suspended at a breakpoint. A yellow arrow in the indicator margin flags the next statement that will execute when you resume running the program. In this case, because the breakpoint is also here, the next statement indicator appears in the margin embedded within the breakpoint glyph.

![](bbox=[0.12, 0.4, 0.875, 0.675])

FIGURE 6.25 Stopping at a breakpoint.

When execution is paused, you can change the next line of code to be executed. By default, of course, this is the line of code where operations were paused. (Recall that execution stops just before running the line of code matched with the breakpoint.) But you can manually specify the next line of code to run by dragging the yellow “next statement” arrow to any other executable line within the code editor.

In Figure 6.26, this feature has been used to jump out of the `WriteLine` loop. Normal flow through the code has been circumvented, and instead of continuing to spin through the `for` loop, the program immediately executes the line of code just after the loop. You can see the arrow and highlighting that show the next line of code and the breakpoint are no longer at the same location within the code file.