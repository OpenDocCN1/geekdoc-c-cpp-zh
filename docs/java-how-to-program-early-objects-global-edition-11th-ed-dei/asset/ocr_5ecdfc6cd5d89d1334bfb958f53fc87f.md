its from ExceptionA and ExceptionC inherits from ExceptionB. Write a program to demonstrate that the catch block for type ExceptionA catches exceptions of types ExceptionB and ExceptionC.

# 11.17 (Catching Exceptions Using Class Exception) Write a program that demonstrates how various exceptions are caught with catch (Exception exception)

This time, define classes ExceptionA (which inherits from class Exception) and ExceptionB (which inherits from class ExceptionA). In your program, create try blocks that throw exceptions of types ExceptionA, ExceptionB, NullPointerException and IOException. All exceptions should be caught with catch blocks specifying type Exception.

# 11.18 (Output of Code Snippet) What will be the output of the following code snippet?

```
try {
    String name = null;
    System.out.printf("The length of the string is - %d", name.length());
}
catch (RuntimeException e) {
    System.out.print("Runtime Exception");
}
catch (NullPointerException e) {
    System.out.print("Null Pointer Exception");
}
```

# 11.19 (Custom Exception Class) Create a custom exception class ValidationException. Create a class Phone that has a constructor with two parameters name and serialNumber. Throw a ValidationException from class Phone's constructor if an empty value is passed for either parameter or if the serial number is not exactly 16 digits. Demonstrate this exception class using a Java application.

# 11.20 (Rethrowing Exceptions) Write a program that illustrates rethrowing an exception. Define methods someMethod and someMethod2. Method someMethod2 should initially throw an exception. Method someMethod should call someMethod2, catch the exception and rethrow it. Call someMethod from method main, and catch the rethrown exception. Print the stack trace of this exception.

# 11.21 (Catching Exceptions Using Outer Scope) Write a program showing that a method with its own try block does not have to catch every possible error generated within the try. Some exceptions can slip through to, and be handled in, other scopes.