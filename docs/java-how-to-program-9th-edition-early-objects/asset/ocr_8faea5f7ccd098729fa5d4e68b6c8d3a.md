```
Exception thrown in method3

java.lang.Exception: Exception thrown in method3
	at UsingExceptions.method3(UsingExceptions.java:49)
	at UsingExceptions.method2(UsingExceptions.java:43)
	at UsingExceptions.method1(UsingExceptions.java:37)
	at UsingExceptions.main(UsingExceptions.java:10)

Stack trace from getStackTrace:
Class                          File                   Line   Method
UsingExceptions   UsingExceptions.java   49   method3
UsingExceptions   UsingExceptions.java   43   method2
UsingExceptions   UsingExceptions.java   37   method1
UsingExceptions   UsingExceptions.java   10   main
```

Fig. 11.5 | Stack unwinding and obtaining data from an exception object. (Part 2 of 2.)

again—method2 terminates at line 43 and returns control to the statement in method1 that invoked method2 (i.e., line 37). Because no try block encloses line 37, stack unwinding occurs one more time—method1 terminates at line 37 and returns control to the statement in main that invoked method1 (i.e., line 10). The try block at lines 8–11 encloses this statement. The exception has not been handled, so the try block terminates and the first matching catch block (lines 12–31) catches and processes the exception. If there were no matching catch blocks, and the exception is not declared in each method that throws it, a compilation error would occur. Remember that this is not always the case—for unchecked exceptions, the application will compile, but it will run with unexpected results.

# Obtaining Data from an Exception Object

Recall that exceptions derive from class Throwable. Class Throwable offers a printStackTrace method that outputs to the standard error stream the stack trace (discussed in Section 11.2). Often, this is helpful in testing and debugging. Class Throwable also provides a getStackTrace method that retrieves the stack-trace information that might be printed by printStackTrace. Class Throwable’s getMessage method returns the descriptive string stored in an exception.

> **Error-Prevention Tip 11.6**
> An exception that’s not caught in an application causes Java’s default exception handler to run. This displays the name of the exception, a descriptive message that indicates the problem that occurred and a complete execution stack trace. In an application with a single thread of execution, the application terminates. In an application with multiple threads, the thread that caused the exception terminates.

> **Error-Prevention Tip 11.7**
> Throwable method toString (inherited by all Throwable subclasses) returns a String containing the name of the exception’s class and a descriptive message.

The catch handler in Fig. 11.5 (lines 12–31) demonstrates getMessage, printStackTrace and getStackTrace. If we wanted to output the stack-trace information to