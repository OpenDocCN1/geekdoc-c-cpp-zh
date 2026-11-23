
Exception: Number should be between 0 and 5. You typed in 10
Thank you
An exception was thrown.
An exception was thrown. Message: An exception was thrown.
An exception was thrown. Message: Input string was not in a correct format.
Thank you
Input a number between 0 and 5 (or just hit return to exit)>
Thank you

## Catching Exceptions from Other Code

The previous example demonstrates the handling of two exceptions. One of them,
IndexOutOfRangeException, was thrown by your own code. The other, FormatException, was thrown
from inside one of the base classes. It is very common for code in a library to throw an exception if it detects
that some problem has occurred, or if one of the methods has been called inappropriately by being passed
the wrong parameters. However, library code rarely attempts to catch exceptions; this is regarded as the
responsibility of the client code.

Often, you will find that exceptions are thrown from the base class libraries while you are debugging.
The process of debugging to some extent involves determining why exceptions have been thrown
and removing the causes. Your aim should be to ensure that by the time the code is actually shipped,
exceptions do occur only in very exceptional circumstances, and if possible, are handled in some
appropriate way in your code.

## System.Exception Properties

The example has illustrated the use of only the Message property of the exception object. However, a
number of other properties are available in System.Exception, as shown in the following table.

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| Data | This provides you with the ability to add key/value statements to the exception that can be used to supply extra information about the exception. |
| HelpLink | This is a link to a help file that provides more information about the exception. |
| InnerException | If this exception was thrown inside a catch block, then InnerException contains the exception object that sent the code into that catch block. |
| Message | This text that describes the error condition. |
| Source | This is the name of the application or object that caused the exception. |
| StackTrace | This provides details of the method calls on the stack (to help track down the method that threw the exception). |
| TargetSite | This is a .NET reflection object that describes the method that threw the exception. |

Of these properties, StackTrace and TargetSite are supplied automatically by the .NET runtime if a
stack trace is available. Source will always be filled in by the .NET runtime as the name of the assembly in
which the exception was raised (though you might want to modify the property in your code to give more
specific information), whereas Data, Message, HelpLink, and InnerException must be filled in by the
code that threw the exception, by setting these properties immediately before throwing the exception. For
example, the code to throw an exception might look something like this:

```
if (ErrorCondition == true)
{
    Exception myException = new ClassMyException("Help!!!");
    myException.Source = "My Application Name";
    myException.HelpLink = "MyHelpFile.txt";
    myException.Data["ErrorDate"] = DateTime.Now;
    myException.Data.Add("AdditionalInfo", "Contact Bill from the Blue Team");
	throw myException;
}
```

Here, ClassMyException is the name of the particular exception class you are throwing. Note that it is common practice for the names of all exception classes to end with Exception. Also, note that the Data property is assigned in two possible ways.

## What Happens If an Exception Isn’t Handled?

Sometimes an exception might be thrown, but there might not be a catch block in your code that is able to handle that kind of exception. The SimpleExceptions example can serve to illustrate this. Suppose, for example, that you omitted the FormatException and catch-all catch blocks, and supplied only the block that traps an IndexOutOfRangeException. In that circumstance, what would happen if a FormatException were thrown?

The answer is that the .NET runtime would catch it. Later in this section, you learn how you can nest try blocks, and in fact, there is already a nested try block behind the scenes in the example. The .NET runtime has effectively placed the entire program inside another huge try block — it does this for every .NET program. This try block has a catch handler that can catch any type of exception. If an exception occurs that your code does not handle, the execution flow will simply pass right out of your program and be trapped by this catch block in the .NET runtime. However, the results of this probably will not be what you want. What happens is that the execution of your code will be terminated promptly; the user will see a dialog box that complains that your code has not handled the exception, and that provides any details about the exception. The .NET runtime was able to retrieve. At least the exception will have been caught! This is what happened earlier in Chapter 2, “Core C#”, in the Vector example when the program threw an exception.

In general, if you are writing an executable, try to catch as many exceptions as you reasonably can and handle them in a sensible way. If you are writing a library, it is normally best not to handle exceptions (unless a particular exception represents something wrong in your code that you can handle, but instead, assume that the calling code will handle any errors it encounters. However, you may nevertheless want to catch any Microsoft-defined exceptions, so that you can throw your own exception objects that give more specific information to the client code.

## Nested try Blocks

One nice feature of exceptions is that you can nest try blocks inside each other, like this:

```
try
{
	// Point A
	try
	{
	} // Point B
}
catch
{
} // Point C
finally
{
} // clean up
} // Point D
catch
{
	// error handling
}
finally
{
	// clean up
}
```

Although each try block is accompanied by only one catch block in this example, you could string several catch blocks together, too. This section takes a closer look at how nested try blocks work.

If an exception is thrown inside the outer try block but outside the inner try block (points A and D), the situation is no different from any of the scenarios you have seen before: either the exception is caught by the outer catch block and the outer finally block is executed, or the finally block is executed and the .NET runtime handles the exception.

If an exception is thrown in the inner try block (point B), and there is a suitable inner catch block to handle the exception, then, again, you are in familiar territory: the exception is handled there, and the inner finally block is executed before execution resumes inside the outer try block at point D.

Now suppose that an exception occurs in the inner try block, but there isn’t a suitable inner catch block to handle it. This time, the inner finally block is executed as usual, but then the .NET runtime will have no choice but to leave the entire inner try block to search for a suitable exception handler. The next obvious place to look is in the outer catch block. If the system finds one here, then that handler will be executed and then the outer finally block will be executed. If there is no suitable handler here, the search for one will go on. In this case, it means the outer finally block will be executed, and then, because there are no more catch blocks, control will be transferred to the .NET runtime. Note that the code beyond point D in the outer try block is not executed at any point.

An even more interesting thing happens if an exception is thrown at point C. If the program is at point C, it must already be processing an exception that was thrown at point B. It is quite legitimate to throw another exception from inside a catch block. In this case, the exception is treated as if it had been thrown by the outer try block, so flow of execution will immediately leave the inner catch block, and execute the inner finally block, before the system searches the outer catch block for a handler. Similarly, if an exception is thrown in the inner finally block, control will immediately be transferred to the best appropriate handler, with the search starting at the outer catch block.

> It is perfectly legitimate to throw exceptions from catch and finally blocks.

Although the situation has been shown with just two try blocks, the same principles hold no matter how many try blocks you nest inside each other. At each stage, the .NET runtime will smoothly transfer control through the try blocks, looking for an appropriate handler. At each stage, as control leaves a catch block, any cleanup code in the corresponding finally block (if present) will be executed, but no code outside any finally block will be run until the correct catch handler has been found and run.

The nesting of try blocks can also occur between methods themselves. For example, if method A calls method B from within a try block, then method B itself has a try block within it as well.

You have now seen how having nested try blocks can work. The obvious next question is why would you want to do that? There are two reasons:

- To modify the type of exception thrown
- To enable different types of exception to be handled in different places in your code
