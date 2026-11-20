```
main[1] step
>
Step completed: "thread-main", Account.deposit(), line=22 bci=0
22 if (depositAmount > 0.0) { // if the depositAmount is valid
main[1]
```

Fig. E.13 | Stepping into the credit method.

print the new account balance (Fig. E.14). In lengthy methods, you may want to look at a few key lines of code, then continue debugging the caller's code. The step up command is useful for situations in which you do not want to continue stepping through the entire method line by line.

```
main[1] step up
>
Step completed: "thread-main", AccountTest.main(), line=18 bci=65
18 System.out.printf("new account balance: $%.2f%n",
main[1]
```

Fig. E.14 | Stepping out of a method.

+   6. Using the cont command to continue execution. Enter the cont command (Fig. E.15) to display the new balance. At this point the application and the debugger terminate.

```
main[1] cont
> new account balance: $75.00
The application exited
C:\\examples\\appE>
```

Fig. E.15 | Continuing execution of the AccountTest application.

+   7. Restarting the debugger. Restart the debugger by typing jdb.

+   8. Setting a breakpoint. Breakpoints persist only until the end of the debugging session in which they're set—once the debugger exits, all breakpoints are removed. (In Section E.6, you'll learn how to manually clear a breakpoint before the end of the debugging session.) Thus, the breakpoint for line 15 in Step 2 no longer exists upon restarting the debugger in Step 7. To reset the breakpoint at line 15, once again type stop at AccountTest:15.

+   9. Running the application. Type run AccountTest to run the application. As in Step 3, AccountTest runs until the breakpoint at line 15 is reached, then the debugger pauses and waits for the next command.