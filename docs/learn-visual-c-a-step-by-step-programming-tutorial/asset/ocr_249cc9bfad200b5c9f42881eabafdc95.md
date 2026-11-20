# Run-Time Error Trapping and Handling

Run-time errors (referred to in Visual C# as exceptions) are “catchable.” That is, Visual C# recognizes an error has occurred and enables you to catch it and take corrective action (handle the error). As mentioned, if an error occurs and is not caught, your program will usually end in a rather unceremonious manner. Most run-time errors occur when your application is working with files, either trying to open, read, write or save a file. Other common run-time errors are divide by zero, overflow (exceeding a data type’s range) and improper data types.

Visual C# uses a structured approach to catching and handling exceptions. The structure is referred to as a try/catch/finally block. And the annotated syntax for using this block is: try

```
{
    // here is code you try where some kind of
    // error may occur
}
catch (ExceptionType ex)
{
    // if error described by exception of ExceptionType
    // occurs, process this code
}
catch (Exception ex)
{
    // if any other error occurs, process this code
}
finally
{
    // Execute this code whether error occurred or not
    // this block is optional
}
// Execution continues here
```

The above code works from the top, down. It ‘tries’ the code between try and the first catch statement. If no error is encountered, any code in the finally block will be executed and the program will continue after the right brace closing the try/catch/finally block. If an exception (error) occurs, the program will look to find, if any, the first catch statement (you can have multiple catch statements and must have at least one) that matches the exception that occurred. If one is found, the code in that respective block is executed (code to help clear up the error – the exception handling), then the code in the finally block, then program execution continues after the closing brace. If an error occurs that doesn’t match a particular exception, the code in the ‘generic’ catch block is executed, followed by the code in the finally block. And, program execution continues after the closing brace.