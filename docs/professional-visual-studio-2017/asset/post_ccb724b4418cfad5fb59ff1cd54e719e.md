
is being debugged and will not affect your code.
You can create tracepoints from an existing breakpoint using the Breakpoint Settings subwindow. In the subwindow, click on the Actions checkbox to show the details, as found in Figure 31-13.

![](img/4b094f2fedf2a850ca45ab75a3c83389_921_0.png)

### FIGURE 31-13

The result of hitting a tracepoint is to display a message in the Output window. In the text box for the tracepoint, enter the message that you want displayed. There are a number of variables that can be used to display the current state. These variables are prefixed by a dollar sign ($) and are available through IntelliSense. Figure 31-13 includes the available variables. They are:

- $ADDRESS : The current instructions
- $CALLER : The name of the function that called the current method
- $CALLSTACK : The current call stack
- $FUNCTION : The name of the current function
- $PID : The current process ID
- $PNAME : The name of the current process
- $TID : The current thread ID
- $TNAME : The name of the current thread

By default, after a tracepoint action has been defined, the Continue Execution check box will be checked, so the application will not break at this point. Unchecking this option causes the application to break at the tracepoint as if it were a breakpoint. The message will be printed prior to the application breaking.

After you set a tracepoint, the code window changes the appearance of that line of code to indicate that a tracepoint has been set. This is shown in the top left corner of Figure 31-13, where the tracepoint appears with a red diamond in the margin.

If the Continue Execution check box is unchecked, the visual appearance of the tracepoint becomes the same as that of a breakpoint. The rationale for this behavior is that the diamond-shaped visual cue indicates that the debugger will not stop at the tracepoint, rather than indicating that there are actions associated with the tracepoint.

## EXECUTION CONTROL

After reaching a breakpoint, it is often useful to step through code and review both variable values and program execution. Visual Studio 2017 not only enables you to step through your code, but it also permits you to adjust the execution point to backtrack or even repeat operations. The line of code about to be executed is highlighted, and an arrow displays on the left, as shown in Figure 31-14.

![](img/4b094f2fedf2a850ca45ab75a3c83389_922_0.png)

### FIGURE 31-14

### Stepping through Code

The first step to manipulate the execution point is simply to step through code in the expected order of execution. You can use three sizes of increments to step the debugger forward. It is important to remember that when stepping through code it is actually being run, so variable values may change as you progress through the application.

### Stepping Over (F10)

Stepping Over is fully executing the line that currently has focus and progressing to the next line in the current code block. If the end of the code block has been reached, Stepping Over returns to the calling code block.

### Stepping Into (F11)

Stepping Into behaves the same as Stepping Over when the line is a simple operator, such as a numeric operation or a cast. When the line is more complex, Stepping Into steps through all user code. For example, in the following code snippet, pressing F10 through the TestMethod steps through only the lines of code within TestMethod. Pressing F11 steps through TestMethod until the MethodA call is made, and then the debugger steps through MethodA before returning to TestMethod:

```
public void TestMethod()
{
    int x = 5 + 5;
    MethodA();
}

private void MethodA()
{
    Console.WriteLine("Method A being executed");
}
```

### Stepping Out (Shift+F11)

If you step into a long method by accident, it is quite often convenient to step back out of that method without having to either step over every line in that method or set a breakpoint at the end of the method. Stepping Out moves the cursor out of the current method to where it was called. Considering the previous snippet, if you entered MethodA, pressing Shift+F11 would immediately return the cursor to the end of TestMethod.

### Step Filtering

One useful feature is the ability to automatically step over properties and operators. In many cases, public properties are simply wrappers for a private member variable, and as a result there is little to be gained from stepping into them while debugging. This debugger option is especially useful if you call a method that passes a number of properties as parameters, such as the method call listed here:

```
printShippingLabel(cust.name, shipTo.street, shipTo.city,
shipTo.state,
shipTo.zipCode);
```

With the Step Over Properties and Operators option enabled, the debugger steps directly into the first line of the `printShippingLabel` method if you press F11. If you need to, you can manually step into a specific property by right-clicking the code editor window and selecting Step Into Specific. This displays a submenu with each of the available properties listed, as shown in Figure 31-15.

![](img/4b094f2fedf2a850ca45ab75a3c83389_924_0.png)

### FIGURE 31-15

The Step Over Properties and Operators option is enabled by default. You can enable or disable it during debugging by right-clicking anywhere in the code editor window and selecting it from the context menu or from the Options dialog window. (Select Tools > Options, and then from the tree view on the left side, select Debugging).

### Run to Cursor

A frequently used mechanism to move through your code while debugging is the Run to Cursor function. While you have stopped at a breakpoint, you can place your cursor anyplace else in the code, right-click, and select Run to Cursor from the context menu. The execution of your application will then continue until it reaches the line of code that had been selected, where it will stop. Consider it to be Step In/Over on steroids.

There are a couple things to note about Run to Cursor functionality. If you click on a line of code that doesn't get hit during execution, the application will continue running, even to termination if that's how the flow of control works. If the application hits a line of code that requires user input before continuing, the breakpoint at your cursor will still be hit after the input has been provided. And if, while running to your cursor, a different breakpoint is hit, then execution will still stop at your cursor.

Visual Studio 2017 introduced an easier way to invoke the Run to Cursor functionality. Called Run to Click, it reduces the friction associated with Run to Cursor. As you can see in Figure 31-16, there is a green arrow to the left of the beginning of the code. When you click on that arrow, it runs the application, stopping on the current line as a breakpoint. In other words, it's the Run to Cursor function (complete with the same notes and caveats), but instead of needing to use the context menu, it's just a click away.

```
printShippingLabel(myCustomer.Name,
```

### FIGURE 31-16

### Moving the Execution Point

As you become familiar with stepping in and out of functions, you will find that you are occasionally overzealous and accidentally step over the method call you are interested in. In this case, what you need to do is go back and review the last action. Though you can't actually unwind the code and change the application back to its previous state, you can move the execution point so that the method is reevaluated.

To move the current execution point, select and drag the yellow arrow next to the current line of execution (refer to Figure 31-14) forward or backward in the current method. Use this functionality with care because it can result in unintended behavior and variable values.

## EDIT AND CONTINUE

One of the most useful features of Visual Studio 2017 debugging is Edit and Continue. Both C# and Visual Basic have support for Edit and Continue, enabling you to make changes to your application on the fly. Whenever your application is paused, you can make changes to your code and then resume execution. The new or modified code is dynamically added to your application with the changes taking immediate effect.

### Rude Edits

At this point, you are likely wondering whether any limitations exist on the changes that you can make. The answer is yes, and there are quite a few types of rude edits, which refer to any code change that requires the application to be stopped and rebuilt. A full list of rude edits is available from the Visual Studio 2017 help resource under the Edit and Continue topic, and they include the following:

- Making changes to the current, or active, statement
- Making changes to the list of global symbols — such as new types or methods — or changing the signatures of methods, events, or properties
- Making changes to attributes

### Stop Applying Changes

When changes are made to the source code while the application is paused, Visual Studio must integrate, or apply, the changes into the running application. Depending on the type or complexity of the changes made, this could take some time. If you want to cancel this action, you can select Stop Applying Code Changes from the Debug menu.

## SUMMARY

Most developers who use Visual Studio 2017 use breakpoints to track down issues with their applications. In this chapter, you learned how
