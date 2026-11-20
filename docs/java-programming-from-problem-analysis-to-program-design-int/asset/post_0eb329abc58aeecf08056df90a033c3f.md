
## Sample Run 1

```
Line 2: Enter the dividend: 12
Line 5: Enter the divisor: 5
Line 10: Quotient = 2
```

## Sample Run 2

```
Line 2: Enter the dividend: 24
Line 5: Enter the divisor: 0
Line 11: Cannot divide by zero.
```

In Sample Run 1, the value of divisor is nonzero, so no exception occurred. The program calculated and printed the quotient and terminated normally.

In Sample Run 2, the value entered for divisor is 0. In Line 8, the program checks whether divisor is 0. Because divisor is zero, the expression in the if statement fails and the else part executes, which outputs the third line of the sample run.

## Java's Mechanism of Exception Handling

Example 11-1 shows what happens when a division by zero or an input mismatch exception occurs in a program and is not processed. Example 11-2 shows a way to handle a division by zero exception. However, suppose that division by zero occurs in more than one place within the same block. In this case, using if statements may not be the most effective way to handle the exception.

Next, we describe how to handle exceptions using Java's exception handling mechanism. However, first let's note the following.

When an exception occurs, an object of a particular exception class is created. For example, in Sample Run 2 of Example 11-1, an object of the class ArithmeticException is created. Java provides several exception classes to effectively handle certain common exceptions, such as division by zero, invalid input, and file not found. For example, division by zero is an arithmetic error and is handled by the class ArithmeticException. Therefore, when a division by zero exception occurs, the program creates an object of the class ArithmeticException. Similarly, when a Scanner object is used to input data into a program, any invalid input errors are handled using the class InputMismatchException. Note that the class Exception (directly or indirectly) is the superclass of all the exception classes in Java.

NOTE: The section titled Java Exception Hierarchy describes the hierarchy of Java's various built-in exception classes. The section titled Java's Exception Classes describes some of the built-in exception classes and their methods. Both sections appear later in this chapter.

### try/catch/finally Block

Statements that might generate an exception are placed in a try block. The try block might also contain statements that should not be executed if an exception occurs. The try block is followed by zero or more catch blocks. A catch block specifies the type of exception it can catch and contains an exception handler. The last catch block may or may not be followed by a finally block. Any code contained in a finally block always executes, regardless of whether an exception occurs, except when the program exits early from a try block by calling the method System.exit. If a try block has no catch block, then it must have the finally block.

As noted previously, when an exception occurs, Java creates an object of a specific exception class. For example, if a division by zero exception occurs, then Java creates an object of the ArithmeticException class.

The general syntax of the try/catch/finally block is:

```
try
{
    //statements
}
catch (ExceptionClassName1 objRef1)
{
    //exception handler code
}
catch (ExceptionClassName2 objRef2)
{
    //exception handler code
}
...
catch (ExceptionClassNameN objRefN)
{
    //exception handler code
}
finally
{
    //statements
}
```

(A try block contains code for normal circumstances, while a catch block contains code to handle an exception(s).)

Note the following about try/catch/finally blocks:

- If no exception is thrown in a try block, all catch blocks associated with the try block are ignored and program execution resumes after the last catch block.
- If an exception is thrown in a try block, the remaining statements in the try block are ignored. The program searches the catch blocks in the order in which they appear after the try block and looks for an appropriate exception handler.
- If the type of the thrown exception matches the parameter type in one of the catch blocks, the code of that catch block executes and the remaining catch blocks after this catch block are ignored.
- If there is a finally block after the last catch block, the finally block executes regardless of whether an exception occurs.

As noted, when an exception occurs, an object of a particular exception class type is created. The type of exception handled by a catch block is declared in the catch block heading, which is the statement between the parentheses after the keyword catch.

Consider the following catch block:

```
catch (ArithmeticException aeRef)
{
    //exception handler code
}
```

This catch block catches an exception of type ArithmeticException. The identifier aeRef is a reference variable of type ArithmeticException. If an exception of type ArithmeticException is thrown by the try block associated with this catch block, and control reaches this catch block, then the reference parameter aeRef contains the address of the exception object thrown by the try block. Because aeRef contains the address of the exception object, you can access the exception object through the variable aeRef. The object aeRef stores a detailed description of the thrown exception. You can use the method toString (or the method getMessage) to retrieve the message containing the description of the thrown exception. Example 11-3 illustrates how to use the method toString to retrieve the description of the thrown exception.

### ORDER OF CATCH BLOCKS

A catch block can catch either all exceptions of a specific type or all types of exceptions. The heading of a catch block specifies the type of exception it handles. As discussed in Chapter 10, a reference variable of a superclass type can point to an object of its subclass. Therefore, if in the heading of a catch block you declare an exception using the class Exception, then that catch block can catch all types of exceptions because the class Exception is the superclass of all exception classes.

Suppose that an exception occurs in a try block and that exception is caught by a catch block. Then, the remaining catch blocks associated with that try block are ignored.

Therefore, you should be careful about the order in which you list `catch` blocks following a `try` block (putting more specific exceptions before less specific exceptions). For example, consider the following sequence of `try`/`catch` blocks:

```
try          //Line 1
{
  //statements
}
catch (Exception eRef)   //Line 2
{
  //statements
}
catch (ArithmeticException aeRef)   //Line 3
{
  //statements
}
```

Suppose that an exception is thrown in the `try` block. Because the `catch` block in Line 2 can catch exceptions of all types, the `catch` block in Line 3 cannot be reached. This sequence of `try`/`catch` blocks would, in fact, result in a compile-time error. In general, if a `catch` block of a superclass appears before a `catch` block of a subclass, a compilation error will occur. Therefore, in a sequence of `catch` blocks following a `try` block, a `catch` block declaring an exception of a subclass type should be placed before `catch` blocks declaring exceptions of a superclass type. Often it is useful to make sure that all exceptions that might be thrown by a `try` block are caught. In this case, you should make the `catch` block that declares an exception of the class `Exception` type the last `catch` block.

### USING try/catch BLOCKS IN A PROGRAM

Next, we give some examples to illustrate how `try`/`catch` blocks might appear in a program.

As shown in Example 11-1, a common error that might occur while inputting numeric data is typing a nonnumeric character, such as a letter. If the input is invalid, the methods `nextInt` and `nextDouble` throw an `InputMismatchException`. Similarly, another error that might occur when performing numeric calculations is division by zero with integer values. In this case, the program throws an exception of the class `ArithmeticException`. The following program shows how to handle these exceptions.

### EXAMPLE 11-3

```
import java.util.*;

public class ExceptionExample3
{
   static Scanner console = new Scanner(System.in);

   public static void main(String[] args)   //Line 1
   {
      int dividend, divisor, quotient;   //Line 2
```
