
## LISTING 11.4

```
//********************************************************************
//  ExceptionScope.java       Author: Lewis/Loftus
//  Demonstrates exception propagation.
//********************************************************************

public class ExceptionScope
{
   //-----------------------------------------------------------------
   //  Catches and handles the exception that is thrown in level3.
   //-----------------------------------------------------------------
   public void level1()
   {
      System.out.println("\nLevel 1 beginning.");

      try
      {
         level2();
      }
      catch (ArithmeticException problem)
      {
         System.out.println ();
         System.out.println ("The exception message is: " +
            problem.getMessage());
         System.out.println ();
         System.out.println ("The call stack trace:");
         problem.printStackTrace();
         System.out.println ();
      }

      System.out.println("Level 1 ending.");
   }

   //-----------------------------------------------------------------
   //  Serves as an intermediate level. The exception propagates
   //  through this method back to level1.
   //-----------------------------------------------------------------
   public void level2()
   {
      System.out.println("Level 2 beginning.");
      level3 ();
      System.out.println("Level 2 ending.");
   }

```

## LISTING 11.4 continued

```
//--------------------------------------------------
// Performs a calculation to produce an exception. It is not
// caught and handled at this level.
//--------------------------------------------------
public void level3 ()
{
   int numerator = 10, denominator = 0;
   System.out.println("Level 3 beginning.");
   int result = numerator / denominator;
   System.out.println("Level 3 ending.");
}
```

> **KEY CONCEPT**
> A programmer must carefully consider how and where exceptions should be handled, if at all.

A programmer must pick the most appropriate level at which to catch and handle an exception. There is no single best answer as to how to do this. It depends on the situation and the design of the system. Sometimes the right approach will be not to catch an exception at all and let the program terminate.

## SELF-REVIEW QUESTIONS (see answers in Appendix N)

- SR 11.7 What happens if an exception is not caught?

- SR 11.8 How would the result of the Propagation program change if the following code fragment was placed in the level2 method just before the call to the level3 method?

  int num = 10, den = 0;
  int res = num / den;

- SR 11.9 How would the result of the Propagation program change if the following code fragment was placed in the level2 method just after the call to the level3 method?

  int num = 10, den = 0;
  int res = num / den;

## 11.5 The Exception Class Hierarchy

The classes that define various exceptions are related by inheritance, creating a class hierarchy that is shown in part in Figure 11.1

The Throwable class is the parent of both the Error class and the Exception class. Many types of exceptions are derived from the Exception class, and these classes also have many children. Though these high-level classes are defined in the java.lang package, many child classes that define specific exceptions are part of several other packages. Inheritance relationships can span package boundaries.

![](img/1efaab5d34a978460f04ec9facb45c1a_573_0.png)

FIGURE 11.1 Part of the Error and Exception class hierarchy

We can define our own exceptions by deriving a new class from Exception or one of its descendants. The class we choose as the parent depends on what situation or condition the new exception represents.

KEY CONCEPT
A new exception is defined by deriving a new class from the Exception class or one of its descendants.

The program in Listing 11.5 instantiates an exception object and throws it. The exception is created from the OutOfRangeException class, which is shown in Listing 11.6. Note that this exception is not part of the Java standard class library. It was created to represent the situation in which a value is outside a particular valid range.

## LISTING 11.5

```
//************************************************************
// CreatingExceptions.java Author: Lewis/Loftus
// Demonstrates the ability to define an exception via inheritance.
//************************************************************

import java.util.Scanner;

public class CreatingExceptions
{
   //----------------------------------------------------------
   // Creates an exception object and possibly throws it.
   //----------------------------------------------------------
   public static void main (String[] args) throws OutOfRangeException
   {
      final int MIN = 25, MAX = 40;

      Scanner scan = new Scanner (System.in);

      OutOfRangeException problem =
         new OutOfRangeException ("Input value is out of range.");

      System.out.print ("Enter an integer value between " + MIN +
         " and " + MAX + ", inclusive: ");
      int value = scan.nextInt();

      // Determine if the exception should be thrown
      if (value < MIN || value > MAX)
         throw problem;

      System.out.println ("End of main method."); // may never reach
   }
}
```

## LISTING 11.5 continued

### OUTPUT

```
Enter an integer value between 25 and 40, inclusive: 69
Exception in thread "main" OutOfRangeException:
  Input value is out of range.
  at CreatingExceptions.main(CreatingExceptions.java:20)
```

After reading in an input value, the main method evaluates it to see whether it
is in the valid range. If not, the throw statement is executed. A throw statement
is used to begin exception propagation. Because the main method does not catch
and handle the exception, the program will terminate if the exception is thrown,
printing the message associated with the exception.

We create the OutOfRangeException class by extending the Exception class.
Often, a new exception is nothing more than what you see in this example:

## LISTING 11.6

```
//////////////////////////////////////////////
//  OutOfRangeException.java   Author: Lewis/Loftus
//
//  Represents an exceptional condition in which a value is out of
//  some particular range.
//////////////////////////////////////////////
public class OutOfRangeException extends Exception
{
  //  Sets up the exception object with a particular message.
  //----------------------------------------------
  OutOfRangeException (String message)
  {
    super (message);
  }
}
```

an extension of some existing exception class that stores a particular message describing the situation it represents. The important point is that the class is ultimately a descendant of the Exception class and the Throwable class, which gives it the ability to be thrown using a throw statement.

The type of situation handled by this program, in which a value is out of range, does not need to be represented as an exception. We've previously handled such situations using conditionals or loops. Whether you handle a situation using an exception or whether you take care of it in the normal flow of your program is an important design decision.

## Checked and Unchecked Exceptions

Some exceptions are checked, whereas others are unchecked. A checked exception must either be caught by a method or it must be listed in the throws clause of any method that may throw or propagate it. A throws clause is appended to the header of a method definition to formally acknowledge that the method will throw or propagate a particular exception if it occurs. An unchecked exception requires no throws clause.

> **KEY CONCEPT**
> The throws clause on a method header must be included for checked exceptions that are not caught and handled in the method.

The only unchecked exceptions in Java are objects of type RuntimeException or any of its descendants. All other exceptions are considered checked exceptions. The main method of the CreatingExceptions program has a throws clause, indicating that it may throw an OutOfRangeException. This throws clause is required because the OutOfRangeException was derived from the Exception class, making it a checked exception.

## SELF-REVIEW QUESTIONS (see answers in Appendix N)

- SR 11.10 What is a checked exception?

- SR 11.11 True or False? Explain.

  - a. An ArithmeticException is an Exception.
  - b. An ArithmeticException is Throwable.
  - c. An ArithmeticException is a checked exception.
  - d. A NoSuchMethodException is a checked exception.
  - e. We can create our own exceptions by extending the Exception class.
  - f. A throws clause must be appended to the header of a method definition if the method may potentially throw an ArithmeticException.

- SR 11.12 What happens if the input to the CreatingExceptions program is 42? What if it is -3?
