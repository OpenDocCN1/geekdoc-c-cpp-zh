
- E.1 Introduction
- E.2 Breakpoints and the run, stop, cont and print Commands
- E.3 The print and set Commands
- E.4 Controlling Execution Using the step, step up and next Commands
- E.5 The watch Command
- E.6 The clear Command
- E.7 Wrap-Up

## E.1 Introduction

In Chapter 2, you learned that there are two types of errors—syntax errors and logic errors—and you learned how to eliminate syntax errors from your code. Logic errors do not prevent the application from compiling successfully, but they do cause an application to produce erroneous results when it runs. The JDK includes software called a debugger that allows you to monitor the execution of your applications so you can locate and remove logic errors. The debugger will be one of your most important application development tools. Many IDEs provide their own debuggers similar to the one included in the JDK or provide a graphical user interface to the JDK’s debugger.

This appendix demonstrates key features of the JDK’s debugger using command-line applications that receive no input from the user. The same debugger features discussed here can be used to debug applications that take user input, but debugging such applications requires a slightly more complex setup. To focus on the debugger features, we’ve opted to demonstrate the debugger with simple command-line applications involving no user input. For more information on the Java debugger visit http://docs.oracle.com/javase/8/docs/technotes/tools/windows/jdb.html.

## E.2 Breakpoints and the run, stop, cont and print Commands

We begin our study of the debugger by investigating breakpoints, which are markers that can be set at any executable line of code. When application execution reaches a breakpoint, execution pauses, allowing you to examine the values of variables to help determine whether logic errors exist. For example, you can examine the value of a variable that stores the result of a calculation to determine whether the calculation was performed correctly. Setting a breakpoint at a line of code that is not executable (such as a comment) causes the debugger to display an error message.

To illustrate the features of the debugger, we use application AccountTest (Fig. E.1), which creates and manipulates an object of class Account (Fig. 3.8). Execution of AccountTest begins in main. Line 5 creates an Account object with an initial balance of $50.00. Recall that Account’s constructor accepts one argument, which specifies the Account’s initial balance. Lines 8–9 output the initial account balance using Account method getBalance. Line 11 declares and initializes a local variable depositAmount. Lines 13–15 then print depositAmount and add it to the Account’s balance using its credit method. Finally, lines 18–19 display the new balance. [Note: The Appendix E examples directory contains a copy of Account.java identical to the one in Fig. 3.8.]

```
```
// Fig. E.1: AccountTest.java
// Create and manipulate an Account object.
public class AccountTest {
   public static void main(String[] args) {
      Account account = new Account("Jane Green", 50.00);

      // display initial balance of Account object
      System.out.printf("initial account balance: $%.2f%n",
         account.getBalance());

      double depositAmount = 25.00; // deposit amount
      System.out.printf("%nadding %.2f to account balance%n%n",
         depositAmount);
      account.deposit(depositAmount); // add to account balance

      // display new balance
      System.out.printf("new account balance: $%.2f%n",
         account.getBalance());
   }
}
```

```
initial account balance: $50.00
adding 25.00 to account balance
new account balance: $75.00
```

Fig. E.1 | Create and manipulate an Account object.

In the following steps, you'll use breakpoints and various debugger commands to examine the value of the variable depositAmount declared in AccountTest (Fig. E.1).

- 1. Opening a command window and changing directories. Open a command window for your platform then change to the appE directory (Appendix E) directory in the book's examples directory.
- 2. Compiling the application for debugging. The Java debugger works only with .class files that were compiled with the -g compiler option, which generates information that is used by the debugger to help you debug your applications. Compile the application with the -g command-line option by typing javac -g *.java. This compiles all of the working directory's .java files for debugging.
- 3. Starting the debugger. In the command window, type jdb (Fig. E.2). This command will start the Java debugger and enable you to use its features.

```
C:\\examples\\appE>javac -g AccountTest.java Account.java
C:\\examples\\appE>jdb
Initializing jdb ...
>
```

Fig. E.2 | Starting the Java debugger.

- 4. **Running an application in the debugger.** Run the AccountTest application through the debugger by typing run AccountTest (Fig. E.3). If you do not set any breakpoints before running your application in the debugger, the application will run just as it would using the java command.

```
C:\examples\AppE>jdb
Initializing jdb ...
> run AccountTest
run AccountTest
Set uncaught java.lang.Throwable
Set deferred uncaught java.lang.Throwable
>
VM Started: initial account balance: $50.00
adding 25.00 to account balance
new account balance: $75.00
The application exited
```

Fig. E.3 | Running the AccountTest application through the debugger.

- 5. **Restarting the debugger.** To make proper use of the debugger, you must set at least one breakpoint before running the application. Restart the debugger by typing jdb.

- 6. **Inserting breakpoints in Java.** You use a breakpoint at a specific line of code in your application. The line numbers used in these steps are from the source code in Fig. E.1. Set a breakpoint at line 8 of Fig. E.1 by typing stop at AccountTest:8 (Fig. E.4). The stop command inserts a breakpoint at the line number specified after the command. You can set as many breakpoints as necessary. Set another breakpoint at line 15 of Fig. E.1 by typing stop at AccountTest:15 (Fig. E.4). When the application runs, it suspends execution at any line that contains a breakpoint. The execution is said to be in Break mode when the debugger pauses the application's execution. Breakpoints can be set even after the debugging process has begun. The debugger command stop in, followed by a class name, a period and a method name (e.g., stop in AccountTest.credit) instructs the debugger to set a breakpoint at the first executable statement in the specified method. The debugger pauses execution when program control enters the method.

```
C:\examples\AppE>jdb
Initializing jdb ...
> stop at AccountTest:8
Deferring breakpoint AccountTest:8.
It will be set after the class is loaded.
> stop at AccountTest:15
Deferring breakpoint AccountTest:15.
It will be set after the class is loaded.
>
```

Fig. E.4 | Setting breakpoints at lines 8 and 15.

- 7. Running the application and beginning the debugging process. Type run AccountTest to execute the application and begin the debugging process (Fig. E.5). The debugger prints text indicating that breakpoints were set at lines 8 and 15 of Fig. E.1. It calls each breakpoint a “deferred breakpoint” because each was set before the application began running in the debugger. The application pauses when execution reaches the breakpoint on line 8. At this point, the debugger notifies you that a breakpoint has been reached and it displays the source code at that line (8). That line of code is the next statement that will execute. It will be set after the class is loaded.

```
> run AccountTest
run AccountTest
Set uncaught java.lang.Throwable
Set deferred uncaught java.lang.Throwable
>
VM Started: Set deferred breakpoint AccountTest:15
Set deferred breakpoint AccountTest:8
Breakpoint hit: "thread-main", AccountTest.main(), line=8 bci=13
8
System.out.printf("initial account balance: $%.2f%n",
main[1]
```

Fig. E.5 | Restarting the AccountTest application.

- 8. Using the cont command to resume execution. Type cont. The cont command causes the application to continue running until the next breakpoint is reached (line 15), at which point the debugger notifies you (Fig. E.6). AccountTest’s normal output appears between messages from the debugger.

```
main[1] cont
> initial account balance: $50.00
adding 25.00 to account balance
Breakpoint hit: "thread-main", AccountTest.main(), line=15 bci=60
15
account.deposit(depositAmount); // add to account balance
main[1]
```

Fig. E.6 | Execution reaches the second breakpoint.

- 9. Examining a variable’s value. Type print depositAmount to display the current value stored in the depositAmount variable (Fig. E.7). The print command allows you to peek inside the computer at the value of one of your variables. This command will help you find and eliminate logic errors in your code. The value displayed is 25.00—the value assigned to depositAmount in line 15 of Fig. E.1.
