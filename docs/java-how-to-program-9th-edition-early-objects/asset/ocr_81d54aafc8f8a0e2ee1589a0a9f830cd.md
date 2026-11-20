# Section 11.5 Java Exception Hierarchy

+   - All Java exception classes inherit directly or indirectly from class Exception.
+   - Programmers can extend the Java exception hierarchy with their own exception classes.
+   - Class Throwable is the superclass of class Exception and is therefore also the superclass of all exceptions. Only Throwable objects can be used with the exception-handling mechanism.
+   - Class Throwable (p. 447) has two subclasses: Exception and Error.
+   - Class Exception and its subclasses represent problems that could occur in a Java program and be caught by the application.
+   - Class Error and its subclasses represent problems that could happen in the Java runtime system. Errors happen infrequently and typically should not be caught by an application.
+   - Java distinguishes between two categories of exceptions (p. 448): checked and unchecked.
+   - The Java compiler does not check to determine if an unchecked exception is caught or declared. Unchecked exceptions typically can be prevented by proper coding.
+   - Subclasses of RuntimeException represent unchecked exceptions. All exception types that inherit from class Exception but not from RuntimeException (p. 448) are checked.
+   - If a catch block is written to catch exception objects of a superclass type, it can also catch all objects of that class's subclasses. This allows for polymorphic processing of related exceptions.

# Section 11.6 finally block

+   - Programs that obtain certain types of resources must return them to the system to avoid so-called resource leaks (p. 450). Resource-release code typically is placed in a finally block (p. 450).
+   - The finally block is optional. If it's present, it's placed after the last catch block.
+   - The finally block will execute whether or not an exception is thrown in the corresponding try block or any of its corresponding catch blocks.
+   - If an exception cannot be caught by one of that try block's associated catch handlers, control proceeds to the finally block. Then the exception is passed to the next outer try block.
+   - If a catch block throws an exception, the finally block still executes. Then the exception is passed to the next outer try block.
+   - A throw statement (p. 453) can throw any Throwable object.
+   - Exceptions are rethrown (p. 453) when a catch block, upon receiving an exception, decides either that it cannot process that exception or that it can only partially process it. Rethrowing an exception defers the exception handling (or perhaps a portion of it) to another catch block.
+   - When a rethrow occurs, the next enclosing try block detects the rethrown exception, and that try block's stack blocks attempt to handle it.

# Section 11.7 Stack Unwinding and Obtaining Information from an Exception Object

+   - When an exception is thrown but not caught in a particular scope, the method-call stack is unwound, and an attempt is made to catch the exception in the next outer try statement.
+   - Class Throwable offers a printStackTrace method that prints the method-call stack. Often, this is helpful in testing and debugging.
+   - Class Throwable also provides a getStackTrace method that obtains the same stack-trace information that's printed by printStackTrace (p. 456).
+   - Class Throwable's getMessage method (p. 456) returns the descriptive string stored in an exception.
+   - Method getStackTrace (p. 456) obtains the stack-trace information as an array of StackTraceElement objects. Each StackTraceElement represents one method call on the method-call stack.