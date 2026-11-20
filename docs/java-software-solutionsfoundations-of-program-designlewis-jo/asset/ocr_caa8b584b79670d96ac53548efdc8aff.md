# LISTING 11.5 continued

# OUTPUT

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

# LISTING 11.6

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