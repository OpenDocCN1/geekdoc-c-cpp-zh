**Good Programming Practice 11.1**

Exception handling removes error-processing code from the main line of a program’s code to improve program clarity. Do not place try...catch...finally around every statement that may throw an exception. This decreases readability. Rather, place one try block around a significant portion of your code, follow the try with catch blocks that handle each possible exception and follow the catch blocks with a single finally block (if one is required).

# 11.7 Stack Unwinding and Obtaining Information from an Exception

When an exception is thrown but not caught in a particular method, the method-call stack is “unwound,” and an attempt is made to catch the exception in the next outer try block. This process is called stack unwinding. Unwinding the method-call stack means that the method in which the exception was not caught terminates, all local variables in that method go out of scope and control returns to the statement that originally invoked that method. If a try block encloses that statement, an attempt is made to catch the exception. If a try block does not enclose that statement or if the exception is not caught, stack unwinding occurs again. Figure 11.6 demonstrates stack unwinding, and the exception handler in main shows how to access the data in an exception object.

```
// Fig. 11.6: UsingExceptions.java
// Stack unwinding and obtaining data from an exception object.

public class UsingExceptions {
   public static void main(String[] args) {
      try {
         method1();
      }
      catch (Exception exception) { // catch exception thrown in method1
         System.err.printf("%s%n%n", exception.getMessage());
         exception.printStackTrace();
      }

      // obtain the stack-trace information
      StackTraceElement[] traceElements = exception.getStackTrace();

      System.out.printf("%nStack trace from getStackTrace:%n");
      System.out.println("Class\\File\\Line\\Method");

      // loop through traceElements to get exception description
      for (StackTraceElement element : traceElements) {
         System.out.printf("%s %s", element.getClassName(),
            element.getFileName());
         System.out.printf("%s%s", element.getLineNumber(),
            element.getMethodName());
      }
   }
}
```

Fig. 11.6 | Stack unwinding and obtaining data from an exception object. (Part 1 of 2)