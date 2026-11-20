![](bbox=[0.156, 0.106, 0.843, 0.447])

Fig. 11.4 | Portion of class Throwable's inheritance hierarchy.

The Java exception hierarchy contains hundreds of classes. Information about Java's exception classes can be found throughout the Java API. You can view Throwable's documentation at

```
http://docs.oracle.com/javase/8/docs/api/java/lang/Throwable.html
```

From there, you can look at this class's subclasses to get more information about Java's Exceptions and Errors.

# Checked vs. Unchecked Exceptions

Java distinguishes between checked exceptions and unchecked exceptions. This distinction is important, because the Java compiler enforces special requirements for checked exceptions (discussed momentarily). An exception's type determines whether it's checked or unchecked.

# RuntimeExceptions Are Unchecked Exceptions

All exception types that are direct or indirect subclasses of RuntimeException (package java.lang) are unchecked exceptions. These are typically caused by defects in your program's code. Examples of unchecked exceptions include:

+   - ArrayIndexOutOfBoundsExceptions (discussed in Chapter 7)—You can avoid these by ensuring that your array indices are always greater than or equal to 0 and less than the array's length.
+   - ArithmeticExceptions (shown in Fig. 11.3)—You can avoid the ArithmeticException that occurs when you divide by zero by checking the denominator to determine whether it's 0 before performing the calculation.