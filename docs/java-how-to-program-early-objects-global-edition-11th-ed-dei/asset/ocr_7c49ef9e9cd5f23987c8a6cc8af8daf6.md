10. Using the next command. Type next. This command behaves like the step command, except when the next statement to execute contains a method call. In that case, the called method executes in its entirety and the application advances to the next executable line after the method call (Fig. E.16). Recall from Step 4 that the step command would enter the called method. In this example, the next command causes Account method credit to execute, then the debugger pauses at line 18 in AccountTest.

```
main[1] next
>
Step completed: "thread-main", AccountTest.main(), line=18 bci=65
18 System.out.printf("new account balance: $%.2f%n",
main[1]
```

Fig. E.16 | Stepping over a method call.

11. Using the exit command. Use the exit command to end the debugging session (Fig. E.17). This command causes the AccountTest application to immediately terminate rather than execute the remaining statements in main. When debugging some types of applications (e.g., GUI applications), the application continues to execute even after the debugging session ends.

```
main[1] exit
C:\examples\appE>
```

Fig. E.17 | Exiting the debugger.

# E.5 The watch Command

In this section, we present the watch command, which tells the debugger to watch a field. When that field is about to change, the debugger will notify you. In this section, you'll learn how to use the watch command to see how the Account object's field balance is modified during the execution of the AccountTest application.

As in the preceding two sections, we assume that you've followed Step 1 and Step 2 in Section E.2 to open the command window, change to the correct examples directory and compile classes AccountTest and Account for debugging (i.e., with the -g compiler option).

+   1. Starting the debugger. Start the debugger by typing jdb.

+   2. Watching a class's field. Set a watch on Account's balance field by typing watch Account.balance (Fig. E.18). You can set a watch on any field during execution of the debugger. Whenever the value in a field is about to change, the debugger enters break mode and notifies you that the value will change. Watches can be placed only on fields, not on local variables.

+   3. Running the application. Run the application with the command run AccountTest. The debugger will now notify you that field balance's value will change (Fig. E.19). When the application begins, an instance of Account is cre-