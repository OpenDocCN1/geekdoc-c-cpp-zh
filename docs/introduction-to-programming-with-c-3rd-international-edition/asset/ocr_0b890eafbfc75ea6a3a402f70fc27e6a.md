Is (x > 0 && x < 10) the same as ((x > 0) && (x < 10))? Is (x > 0 || x < 10) the same as ((x > 0) || (x < 10))? Is (x > 0 || x < 10 && y < 0) the same as (x > 0 || (x < 10 && y < 0))?

# 3.16 Debugging

Debugging is the process of finding and fixing errors in a program.

As discussed in Section 1.9.1, syntax errors are easy to find and easy to correct because the compiler indicates where the errors came from and why they are wrong. Runtime errors are not difficult to find either, since the operating system displays them on the console when the program aborts. Finding logic errors, on the other hand, can be very challenging.

Logic errors are called bugs. The process of finding and correcting errors is called debugging. A common approach to debugging is to use a combination of methods to narrow down to the part of the program where the bug is located. You can hand-trace the program (i.e., catch errors by reading the program), or you can insert print statements in order to show the values of the variables or the execution flow of the program. This approach might work for a short, simple program. However, for a large, complex program, the most effective approach for debugging is to use a debugger utility.

The C++ IDE tools, such as Visual C++, include integrated debuggers. The debugger utilities let you follow the execution of a program. They vary from one system to another, but they all support most of the following helpful features:

+   **Executing a single statement at a time:** The debugger allows you to execute one statement at a time so that you can see the effect of each statement.

+   **Tracing into or stepping over a function:** If a function is being executed, you can ask the debugger to enter the function and execute one statement at a time in the function, or you can ask it to step over the entire function. You should step over the entire function if you know that the function works. For example, always step over system-supplied functions, such as pow(a, b).

+   **Setting breakpoints:** You can also set a breakpoint at a specific statement. Your program pauses when it reaches a breakpoint and displays the line with the breakpoint. You can set as many breakpoints as you want. Breakpoints are particularly useful when you know where your programming error starts. You can set a breakpoint at that line and have the program execute until it reaches the breakpoint.

+   **Displaying variables:** The debugger lets you select several variables and display their values. As you trace through a program, the content of a variable is continuously updated.

+   **Displaying call stacks:** The debugger lets you trace all of the function calls and lists all pending functions. This feature is helpful when you need to see a large picture of the program-execution flow.

+   **Modifying variables:** Some debuggers enable you to modify the value of a variable when debugging. This is convenient when you want to test a program with different samples but do not want to leave the debugger.

> **Tip**
> If you use Microsoft Visual C++, please refer to Learning C++ Effectively with Microsoft Visual C++ in Supplement III C. The supplement shows you how to use a debugger to trace programs and how debugging can help you learn C++ effectively.