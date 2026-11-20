+   - E.1 Introduction
+   - E.2 Breakpoints and the run, stop, cont and print Commands
+   - E.3 The print and set Commands
+   - E.4 Controlling Execution Using the step, step up and next Commands
+   - E.5 The watch Command
+   - E.6 The clear Command
+   - E.7 Wrap-Up

# ## E.1 Introduction

In Chapter 2, you learned that there are two types of errors—syntax errors and logic errors—and you learned how to eliminate syntax errors from your code. Logic errors do not prevent the application from compiling successfully, but they do cause an application to produce erroneous results when it runs. The JDK includes software called a debugger that allows you to monitor the execution of your applications so you can locate and remove logic errors. The debugger will be one of your most important application development tools. Many IDEs provide their own debuggers similar to the one included in the JDK or provide a graphical user interface to the JDK’s debugger.

This appendix demonstrates key features of the JDK’s debugger using command-line applications that receive no input from the user. The same debugger features discussed here can be used to debug applications that take user input, but debugging such applications requires a slightly more complex setup. To focus on the debugger features, we’ve opted to demonstrate the debugger with simple command-line applications involving no user input. For more information on the Java debugger visit http://docs.oracle.com/javase/8/docs/technotes/tools/windows/jdb.html.

# ## E.2 Breakpoints and the run, stop, cont and print Commands

We begin our study of the debugger by investigating breakpoints, which are markers that can be set at any executable line of code. When application execution reaches a breakpoint, execution pauses, allowing you to examine the values of variables to help determine whether logic errors exist. For example, you can examine the value of a variable that stores the result of a calculation to determine whether the calculation was performed correctly. Setting a breakpoint at a line of code that is not executable (such as a comment) causes the debugger to display an error message.

To illustrate the features of the debugger, we use application AccountTest (Fig. E.1), which creates and manipulates an object of class Account (Fig. 3.8). Execution of AccountTest begins in main. Line 5 creates an Account object with an initial balance of $50.00. Recall that Account’s constructor accepts one argument, which specifies the Account’s initial balance. Lines 8–9 output the initial account balance using Account method getBalance. Line 11 declares and initializes a local variable depositAmount. Lines 13–15 then print depositAmount and add it to the Account’s balance using its credit method. Finally, lines 18–19 display the new balance. [Note: The Appendix E examples directory contains a copy of Account.java identical to the one in Fig. 3.8.]