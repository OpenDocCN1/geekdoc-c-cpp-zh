

![](img/9e8943a8ec32fe260d556824a524bdf0_186_0.png)

The application stops at the statement that caused the exception and drops you into the debugger. There you can examine the values of variables, change the values of variables, and step through your code from the point at which the exception occurred by using the Debug toolbar and the various debug windows.

## Using multiple catch handlers

The previous discussion highlighted how different errors throw different kinds of exceptions to represent different kinds of failures. To cope with these situations, you can supply multiple catch handlers, one after the other, such as in the following:

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculation(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
catch (FormatException fEx)
{
    //...
}
catch (OverflowException oEx)
{
    //...
}
```

If the code in the try block throws a FormatException exception, the statements in the catch block for the FormatException exception run. If the code throws an OverflowException exception, the catch block for the OverflowException exception runs.

> Note If the code in the FormatException catch block generates an OverflowException exception, it does not cause the adjacent OverflowException catch block to run. Instead, the exception propagates to the method that invoked this code, as described earlier in this section.

## Catching multiple exceptions

The exception-catching mechanism provided by C# and .NET is quite comprehensive. The .NET libraries define many types of exceptions, and any programs you write can throw most of them.

It's highly unlikely that you'll want to write catch handlers for every possible exception that your code can throw. Remember, your application must be able to handle exceptions that you never even considered when you wrote it! So, how do you ensure that your programs catch and handle all possible exceptions?

The answer to this question lies in the way the different exceptions are related to one another. Exceptions are organized in families called inheritance hierarchies. (You'll learn about inheritance in Chapter 12, “Working with inheritance.”) FormatException and OverflowException both belong to a family called SystemException, as do a number of other exceptions. SystemException is itself a member of a wider family simply called Exception, and this is the great-granddaddy of all exceptions. If you catch Exception, the handler traps every possible exception that can occur.

> Note The Exception family includes a wide variety of exceptions, many of which are intended for use by various parts of .NET. Some of these exceptions are somewhat esoteric, but it's still useful to understand how to catch them.

The next example shows how to catch all possible exceptions:

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculation(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
catch (Exception ex) // this is a general catch handler
{
    //...
}
```

> Note If you want to catch Exception, you can actually omit its name from the catch handler because it is the default exception:

```
catch
 {
 // ...
}
```

However, this is not recommended. The exception object passed to the catch handler can contain useful information concerning the exception, which is not easily accessible when using this version of the catch construct.

There's one final question you should be asking at this point: What happens if the same exception matches multiple catch handlers at the end of a try block? For example, if you catch FormatException and Exception in two different handlers, which one will run? (Or will both execute?)

When an exception occurs, the runtime uses the first handler it finds that matches the exception, and the others are ignored. So, if you place a handler for Exception before a handler for FormatException, the FormatException handler will never run. Therefore, you should place more specific catch handlers above a general catch handler after a try block. If none of the specific catch handlers matches the exception, the general catch handler will run.

## Filtering exceptions

You can filter the exceptions that are matched against catch handlers to ensure that a catch handler is triggered only when additional conditions are met. These conditions take the form of a Boolean expression prefixed by the when keyword. The following example illustrates the syntax:

```
bool catchErrors = ...;
try
{
 ...
}
catch (Exception ex) when (catchErrors == true)
{
 // Handle exceptions only if the catchErrors variable is true
}
```

This example catches all exceptions (the Exception type) depending on the value of the catchErrors Boolean variable. If this variable is false, then no exception handling occurs, and the default exception handling mechanism for the application is used. If catchErrors is true, then the code in the catch block runs to handle the exception.

In the following exercises, you'll see what happens when an application throws an unhandled exception, and then you'll write a try block to catch and handle an exception.

## To observe how the application reports unhandled exceptions

- 1. Start Visual Studio 2022, if it is not already running.

- 2. Open the MathOperators solution, which is located in the \\Microsoft Press\\VCSBS\\ Chapter 6\\MathOperators folder in your Documents folder.

This is a version of the program from Chapter 2, “Working with variables, operators, and expressions,” that demonstrates the different arithmetic operators.

- 3. On the Debug menu, select Start Without Debugging.

> Note For this exercise, ensure that you actually run the application without debugging.

The form appears. You will now enter some text in the Left Operand box that will cause an exception. This operation will demonstrate the lack of robustness in this current version of the program.

- 4. In the Left Operand box, type John, and in the Right Operand box, type 2.

- 5. Select the + Addition button, and then select Calculate.

This input triggers Windows default exception handling. The application simply terminates, and you are returned to the desktop without any explanation of what went wrong!

Now that you have seen how the application behaves when an unhandled exception occurs, the next step is to make the application more robust by handling invalid input and preventing unhandled exceptions from arising.

## To write a try/catch statement block

- 1. Return to Visual Studio 2022.

- 2. On the Debug menu, select Start Debugging.

> Note This time, make sure you run the application in debug mode.

- 3. When the form appears, in the Left Operand box, type John, and in the Right Operand box, type 2.

- 4. Select the + Addition button, and then select Calculate.

This input should cause the same exception that occurred in the previous exercise, except now you're running in debug mode, so Visual Studio traps the exception and reports it.

Visual Studio displays your code and highlights the statement that caused the exception. It also displays a dialog that describes the exception, which in this case is “Input string was not in a correct format.”

![](img/9e8943a8ec32fe260d556824a524bdf0_190_0.png)

You can see that a FormatException was thrown by the call to int.Parse inside the addValues method. The problem is that this method is unable to parse the text John into a valid number.

- 5. In the Exception dialog, select View Details.

The QuickWatch dialog opens, in which you can view more details about the exception.

![](img/9e8943a8ec32fe260d556824a524bdf0_191_0.png)

> Tip Some exceptions are the result of other exceptions raised earlier. The exception reported by Visual Studio is just the final exception in this chain, but it’s usually the earlier exceptions that highlight the real cause of the problem. You can drill into these earlier exceptions by expanding the InnerException property in the View Detail dialog. Inner exceptions might have further inner exceptions, so you should keep digging down until you find an exception with the InnerException property set to null (as shown in the previous image). At this point, you have reached the initial exception, and this exception typically highlights the problem that you need to address.

- 6. Select Close in the QuickWatch dialog.

- 7. In Visual Studio, on the Debug menu, select Stop Debugging.

- 8. Display the code for the file MainPage.xaml.cs in the Code and Text Editor window, and locate the addValues method.

