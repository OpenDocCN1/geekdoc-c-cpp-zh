The method executes the next statement without debugging it (stepping into it). This action is useful primarily if the statement calls a method, but you don’t want to step through every statement in that method. The yellow cursor moves to the second statement of the method, and the program displays the Enter Your Daily Rate prompt in a console window before returning to Visual Studio 2022. (The console window might be hidden behind Visual Studio)

> Tip You can press F10 instead of selecting Step Over on the Debug toolbar.

+   8. On the Debug toolbar, select Step Over again.

This time, the yellow cursor disappears, and the console window gets the focus because the program is executing the Console.ReadLine method and is waiting for you to type something.

+   9. Type 525 in the console window. Then press Enter.

Control returns to Visual Studio 2022. The yellow cursor appears on the third line of the method.

+   10. Hover the cursor over the reference to the line1 variable on either the second or third line of the method. (It doesn’t matter which.)

A ScreenTip appears, displaying the current value of the line1 variable (“525”). You can use this feature to ensure that a variable has been set to an expected value while you step through methods.

![](bbox=[0.18, 0.455, 0.63, 0.58])

+   11. On the Debug toolbar, select Step Out. (This is the seventh button from the left.)

The current method continues to run uninterrupted to its end. The readDouble method finishes, and the yellow cursor is placed back at the first statement of the run method. This statement has now finished running.

> Tip You can press Shift+F11 instead of selecting Step Out on the Debug toolbar.

+   12. On the Debug toolbar, select Step Into.

The yellow arrow (and highlighting) moves to the second statement in the run method:

```
int noOfDays = readInt("Enter the number of days: ");
```

+   13. On the Debug toolbar, select Step Over.

This time, you have chosen to run the method without stepping through it. The console window appears again, prompting you for the number of days.