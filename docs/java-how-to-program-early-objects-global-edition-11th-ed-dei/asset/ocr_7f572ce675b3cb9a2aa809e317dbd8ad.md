7. Running the application and beginning the debugging process. Type run AccountTest to execute the application and begin the debugging process (Fig. E.5). The debugger prints text indicating that breakpoints were set at lines 8 and 15 of Fig. E.1. It calls each breakpoint a “deferred breakpoint” because each was set before the application began running in the debugger. The application pauses when execution reaches the breakpoint on line 8. At this point, the debugger notifies you that a breakpoint has been reached and it displays the source code at that line (8). That line of code is the next statement that will execute. It will be set after the class is loaded.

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

8. Using the cont command to resume execution. Type cont. The cont command causes the application to continue running until the next breakpoint is reached (line 15), at which point the debugger notifies you (Fig. E.6). AccountTest’s normal output appears between messages from the debugger.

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

9. Examining a variable’s value. Type print depositAmount to display the current value stored in the depositAmount variable (Fig. E.7). The print command allows you to peek inside the computer at the value of one of your variables. This command will help you find and eliminate logic errors in your code. The value displayed is 25.00—the value assigned to depositAmount in line 15 of Fig. E.1.