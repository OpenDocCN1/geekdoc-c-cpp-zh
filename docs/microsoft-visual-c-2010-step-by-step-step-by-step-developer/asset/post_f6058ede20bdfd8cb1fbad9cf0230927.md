
In the next exercise, you'll use the Visual Studio 2010 debugger to run your program in slow motion. You'll see when each method is called (which is referred to as stepping into the method) and then see how each return statement transfers control back to the caller (also known as stepping out of the method). While you are stepping in and out of methods, you use the tools on the Debug toolbar. However, the same commands are also available on the Debug menu when an application is running in Debug mode.

## Step through the methods by using the Visual Studio 2010 debugger

- 1. In the Code and Text Editor window, find the run method.

- 2. Move the mouse to the first statement in the run method:
  `double dailyRate = readDouble("Enter your daily rate: ");`

- 3. Right-click anywhere on this line, and on the shortcut menu, click Run To Cursor.
  The program starts and runs until it reaches the first statement in the run method, and then it pauses. A yellow arrow in the left margin of the Code and Text Editor window indicates the current statement, which is also highlighted with a yellow background.

- 4. On the View menu, point to Toolbars, and then make sure that the Debug toolbar is selected.
  If it was not already visible, the Debug toolbar opens. It might appear docked with the other toolbars. If you cannot see the toolbar, try using the Toolbars command on the View menu to hide it, and notice which buttons disappear. Then display the toolbar again. The Debug toolbar looks like this (although the toolbar differs slightly between Visual Studio 2010 and Microsoft Visual C# 2010 Express—it does not contain the Breakpoints button on the right side):

  ![](img/d9ef2aad03011fc9c19e1bfdac39751d_91_0.png)

  Tip To make the Debug toolbar appear in its own window, use the handle at the left end of the toolbar to drag it over the Code and Text Editor window.

- 5. On the Debug toolbar, click the Step Into button. (This is the sixth button from the left.)
  This action causes the debugger to step into the method being called. The yellow cursor jumps to the opening brace at the start of the readDouble method.

- 6. Click Step Into again. The cursor advances to the first statement:
  ```
  Console.Write(p);
  ```

  > Tip You can also press F11 rather than repeatedly clicking Step Into on the Debug toolbar.

- 7. On the Debug toolbar, click Step Over. (This is the seventh button from the left.)
  This action causes the method to execute the next statement without debugging it (stepping into it). The yellow cursor moves to the second statement of the method, and the program displays the Enter your daily rate prompt in a Console window before returning to Visual Studio 2010. (The Console window might be hidden behind Visual Studio.)

  > Tip You can also press F10 rather than clicking Step Over on the Debug toolbar.

- 8. On the Debug toolbar, click Step Over.
  This time, the yellow cursor disappears and the Console window gets the focus because the program is executing the Console.ReadLine method and is waiting for you to type something.

- 9. Type 525 in the Console window, and then press Enter.
  Control returns to Visual Studio 2010. The yellow cursor appears on the third line of the method.

- 10. Hover the mouse over the reference to the line variable on either the second or third line of the method. (It doesn't matter which.)
  A ScreenTip appears, displaying the current value of the line variable ("525"). You can use this feature to make sure that a variable has been set to an expected value while stepping through methods.

- 11. On the Debug toolbar, click Step Out. (This is the eighth button from the left.)
  This action causes the current method to continue running uninterrupted to its end. The readDouble method finishes, and the yellow cursor is placed back at the first statement of the run method.

  > Tip You can also press Shift+F11 rather than clicking Step Out on the Debug toolbar.

- 12. On the Debug toolbar, click Step Into.
  The yellow cursor moves to the second statement in the run method:
  ```
  int noOfDays = readInt("Enter the number of days: ");
  ```

- 13. On the Debug toolbar, click Step Over.
  This time you have chosen to run the method without stepping through it. The Console window appears again, prompting you for the number of days.

- 14. In the Console window, type 17 and then press Enter.
  Control returns to Visual Studio 2010. The yellow cursor moves to the third statement of the run method:
  ```
  writeFee(calculateFee(dailyRate, noOfDays));
  ```

- 15. On the Debug toolbar, click Step Into.
  The yellow cursor jumps to the opening brace at the start of the calculateFee method. This method is called first, before writeFee, because the value returned by this method is used as the parameter to writeFee.

- 16. On the Debug toolbar, click Step Over.
  The yellow cursor jumps back to the third statement of the run method.

- 17. On the Debug toolbar, click Step Into.
  This time, the yellow cursor jumps to the opening brace at the start of the writeFee method.

- 18. Place the mouse over the p variable in the method definition.
  The value of p, 8925.0, is displayed in a ScreenTip.

- 19. On the Debug toolbar, click Step Out.
  The message The consultant's fee is: 9817.5 is displayed in the Console window. (You might need to bring the Console window to the foreground to display it if it is hidden behind Visual Studio 2010.) The yellow cursor returns to the third statement in the run method.

- 20. On the Debug toolbar, click Continue (the first button on the toolbar) to cause the program to continue running without stopping at each statement.

  > Tip You can also press F5 to continue execution in the debugger.

  The application completes and finishes running.

## Using Optional Parameters and Named Arguments

You have seen that by defining overloaded methods you can implement different versions of a method that take different parameters. When you build an application that uses overloaded methods, the compiler determines which specific instances of each method it should use to satisfy each method call. This is a common feature of many object-oriented languages, not just C#.

However, there are other languages and technologies that developers can use for building Windows applications and components that do not follow these rules. A key feature of C# and other languages designed for the .NET Framework is the ability to interoperate with applications and components written by using other technologies. One of the principal technologies used by Microsoft Windows is the Component Object Model, or COM. COM does not support overloaded methods, but instead uses methods that can take optional parameters. To make it easier to incorporate COM libraries and components into a C# solution, C# also supports optional parameters.

Optional parameters are also useful in other situations. They provide a compact and simple solution when it is not possible to use overloading because the types of the parameters do not vary sufficiently to enable the compiler to distinguish between implementations. For example, consider the following method:

```
public void DoWorkWithData(int intData, float floatData, int moreIntData)
{
    ...
}
```

The DoWorkWithData method takes three parameters: two ints and a float. Now suppose you wanted to provide an implementation of DoWorkWithData that took only two parameters: intData and floatData. You can overload the method like this:

```
public void DoWorkWithData(int intData, float floatData)
{
    ...
}
```

If you write a statement that calls the DoWorkWithData method, you can provide either two or three parameters of the appropriate types, and the compiler uses the type information to determine which overload to call:

```
int arg1 = 99;
float arg2 = 100.0F;
int arg3 = 101;

DoWorkWithData(arg1, arg2, arg3); // Call overload with three parameters
DoWorkWithData(arg1, arg2); // Call overload with two parameters
```
