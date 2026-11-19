**Note** Throwing an exception that is not declared in the throw list will cause the function `unexpected` to be invoked. However, a function without exception specification can throw any exception and will not cause `unexpected` to be invoked.

**Note** If a function specifies `bad_exception` in its throw list, the function will throw a `bad_exception` if an unspecified exception is thrown from the function.

# 16.11 What is the purpose of exception specifications? How do you declare a throw list? Can you declare multiple exceptions in a function declaration?

# 16.10 When to Use Exceptions

*Use exceptions for exceptional circumstances, not for simple logic errors that can be caught easily using an `if` statement.*

The `try` block contains the code that is executed in normal circumstances. The `catch` block contains the code that is executed in exceptional circumstances. Exception handling separates error-handling code from normal programming tasks, thus making programs easier to read and to modify. Be aware, however, that exception handling usually requires more time and resources, because it requires instantiating a new exception object, rolling back the call stack, and propagating the exception through the chain of functions invoked to search for the handler.

An exception occurs in a function. If you want the exception to be processed by its caller, you should throw it. If you can handle the exception in the function where it occurs, there is no need to throw or use exceptions.

In general, common exceptions that may occur in multiple classes in a project are candidates for exception classes. Simple errors that may occur in individuals are best handled locally without throwing exceptions.

Exception handling is for dealing with unexpected error conditions. Do not use a `try`-`catch` block to deal with simple, expected situations. Which situations are exceptional and which are expected is sometimes difficult to decide. The point is not to abuse exception handling as a way to deal with a simple logic test.

A general paradigm for exception handling is that you declare to throw an exception in a function as shown in (a) below, and use the function in a `try`-`catch` block as shown in (b).

```
returnType function1(parameterList)
throw (exceptionList)
{
    ...
    if (an exception condition)
        throw AnException(arguments);
    ...
}
```

```
returnType function2(parameterList)
{
    try
    {
        ...
        function1(arguments);
        ...
    }
    catch (AnException& ex)
    {
        Handler;
        ...
    }
}
```

# 16.12 What exceptions should be used in a program?