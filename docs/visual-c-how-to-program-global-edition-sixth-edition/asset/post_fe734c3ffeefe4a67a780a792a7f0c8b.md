
Control continues at the first catch (lines 119–127) following the try block. In this example, the type thrown (Exception) matches the type specified in the catch, so line 121 outputs a message indicating where the exception occurred. Line 124 uses the throw statement to rethrow the exception. This indicates that the catch block performed partial processing of the exception and now is throwing the exception again (in this case, back to the method Main) for further processing.

You also can rethrow an exception with a version of the throw statement which takes an operand that’s the reference to the exception that was caught. It’s important to note, however, that this form of throw statement resets the throw point, so the original throw point’s stack-trace information is lost. Section 13.7 demonstrates using a throw statement with an operand from a catch block. In that section, you’ll see that after an exception is caught, you can create and throw a different type of exception object from the catch block and you can include the original exception as part of the new exception object. Class library designers often do this to customize the exception types thrown from methods in their class libraries or to provide additional debugging information.

> **Software Engineering Observation 13.2**
> In general, it’s considered better practice to throw a new exception and pass the original one to the new exception’s constructor, rather than rethrowing the original exception. This maintains all of the stack-trace information from the original exception. We demonstrate passing an existing exception to a new exception’s constructor in Section 13.7.3.

The exception handling in method ThrowExceptionCatchRethrow does not complete, because the throw statement in line 124 immediately terminates the catch block—if there were any code between line 124 and the end of the block, it would not execute. When line 124 executes, method ThrowExceptionCatchRethrow terminates and returns control to Main in search of an appropriate catch. Once again, the finally block (lines 128–132) executes and outputs a message before control returns to Main. When control returns to Main, the catch block in lines 42–46 catches the exception and displays a message indicating that the exception was caught. Then the program terminates.

## 13.5.5 Returning After a finally Block

The next statement to execute after a finally block terminates depends on the exception-handling state. If the try block successfully completes, or if a catch block catches and handles an exception, the program continues its execution with the next statement after the finally block. However, if an exception is not caught, or if a catch block rethrows an exception, program control continues in the next enclosing try block. The enclosing try could be in the calling method or in one of its callers. It also is possible to nest a try statement in a try block; in such a case, the outer try statement’s catch blocks would process any exceptions that were not caught in the inner try statement. If a try block executes and has a corresponding finally block, the finally block executes even if the try block terminates due to a return statement. The return occurs after the execution of the finally block.

> **Common Programming Error 13.3**
> If an uncaught exception is awaiting processing when the finally block executes, and the finally block throws a new exception that’s not caught in the finally block, the first exception is lost, and the new exception is passed to the next enclosing try block.

> **Error-Prevention Tip 13.4**
> When placing code that can throw an exception in a finally block, always enclose the code in a try statement that catches the appropriate exception types. This prevents the loss of any uncaught and rethrown exceptions that occur before the finally block executes.

> **Software Engineering Observation 13.3**
> Do not place try blocks around every statement that might throw an exception—this can make the program difficult to read. Instead, place one try block around a significant portion of code, and follow this try block with catch blocks that handle each possible exception. Then follow the catch blocks with a single finally block. Use separate try blocks to distinguish between multiple statements that can throw the same exception type.

## 13.6 The using Statement

Typically resource-release code should be placed in a finally block to ensure that a resource is released, regardless of whether there were exceptions when the resource was used in the corresponding try block. An alternative notation—the using statement (not to be confused with the using directive for using namespaces)—simplifies writing code in which you obtain a resource, use the resource in a try block and release the resource in a corresponding finally block. For example, a file-processing app (Chapter 17) could process a file with a using statement to ensure that the file is closed properly when it’s no longer needed. The resource must be an object that implements the IDisposable interface and therefore has a Dispose method. The general form of a using statement is

```
using (var exampleObject = new ExampleClass())
{
    exampleObject.SomeMethod(); // do something with exampleObject
}
```

where ExampleClass is a class that implements the IDisposable interface. This code creates an object of type ExampleClass and uses it in a statement, then calls its Dispose method to release any resources used by the object. The using statement implicitly places the code in its body in a try block with a corresponding finally block that calls the object’s Dispose method. For instance, the preceding brief code segment is equivalent to

```
{
    var exampleObject = new ExampleClass();
    try
    {
        exampleObject.SomeMethod();
    }
    finally
    {
        if (exampleObject != null)
        {
            exampleObject.Dispose();
        }
    }
}
```

The if statement in the finally block ensures that exampleObject is not null—that is, it references an object—otherwise, a NullReferenceException would occur when attempting to call Dispose. Section 13.9 introduces C# 6's new ?. operator, which can be used to express the above if statement more elegantly as a single line of code.

## 13.7 Exception Properties

As we discussed in Section 13.4, exception types derive from class Exception, which has several properties. These frequently are used to formulate error messages indicating a caught exception. Two important properties are Message and StackTrace. Property Message stores the string error message associated with an Exception object. This message can be a default message defined in the exception type or a customized message passed to an Exception object's constructor when the Exception object is thrown. Property StackTrace contains a string that represents the method-call stack. Recall that the runtime environment at all times keeps a list of open method calls that have been made but have not yet returned. The StackTrace represents the series of methods that have not finished processing at the time the exception occurs. If the debugging information that's generated by the compiler for the method is accessible to the IDE (e.g., the code is part of your project, rather than some third-party library), the stack trace also includes line numbers; the first line number indicates the throw point, and subsequent line numbers indicate the locations from which the methods in the stack trace were called.

### 13.7.1 Property InnerException

Another frequently used property is InnerException. When an exception occurs in a class library, it's common for the library to catch that exception, then throw a new one containing information that helps the client code programmer determine the exception's cause. Class library programmers typically "wrap" the original exception object in the new exception object—this gives the client code programmer complete details of what led to the exception.

For example, a programmer implementing libraries used in an accounting system might have account-number processing code in which account numbers are input as strings but represented as ints in the code. Recall that a program can convert strings to int values with int.Parse, which throws a FormatException if it encounters an invalid number format. When this happens, the library programmer might wish to employ a different error message than the default message supplied by FormatException or might wish to indicate a new exception type, such as InvalidAccountNumberException.

In such cases, the library programmer would provide code to catch the FormatException, then create an InvalidAccountNumberException object in the catch block, passing the original exception as a constructor argument. The original exception object becomes the InvalidAccountNumberException object's InnerException. Section 13.8 shows how to create a custom exception class.

When an InvalidAccountNumberException occurs in code that uses the accounting system, the catch handler can reference the original exception via property InnerException. So the InvalidAccountNumberException can indicate both that the user specified an invalid account number and that the number format was invalid. If the InnerException property is null, this indicates that the exception was not caused by another exception.
