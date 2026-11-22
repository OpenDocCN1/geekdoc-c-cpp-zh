# Using Breakpoints

A breakpoint is an instruction to the Debugger to pause execution at that instruction and wait for further instructions (no pun intended). If you have a logic error, a breakpoint can help by allowing you to step your way through your code (refer to the earlier section, “Dealing with logic errors”). By setting breakpoints at various places in your program, you can step through its execution, at the instruction level, to see exactly what it is doing. You can also examine the variables that the program is setting and using, which allows you to determine whether that is where the problem lies.

Returning to the logic error introduced in Figure 8-6, I’m going to set a breakpoint at the entry of the method I think is causing the problem — spend Dollars: — to see whether I can figure out what is going on. In Figure 8-9, I set a breakpoint simply by clicking in the far-left column of the Editor area — this column contains the line numbers, and is also called the gutter.

![](bbox=[0.21, 0.44, 0.91, 0.84])

Figure 8-8: Setting a breakpoint.