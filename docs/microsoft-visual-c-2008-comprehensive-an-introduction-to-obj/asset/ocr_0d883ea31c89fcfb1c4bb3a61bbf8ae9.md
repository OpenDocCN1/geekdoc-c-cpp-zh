In C#, you can't throw an object unless it is an Exception or a descendant of the Exception class. In other words, you cannot throw a double or a BankAccount. However, you can throw any type of Exception at any time, not just Exceptions of your own creation. For example, within any program you can code any of the following:

```
throw(new ApplicationException());
throw(new IndexOutOfRangeException());
throw(new Exception());
```

Of course, you should not throw an IndexOutOfRangeException when you encounter division by 0 or data of an incorrect type; you should use it only when an index (subscript) is too high or too low. However, if a built-in Exception type is appropriate and suits your needs, you should use it. You should not create an excessive number of special Exception types for your classes, especially if the C# development environment already contains an Exception that accurately describes the error. Extra Exception types add a level of complexity for other programmers who will use your classes. Nevertheless, when appropriate, creating a specialized Exception class is an elegant way for you to take care of error situations. They provide you with the capability of separating your error code from the usual, nonexceptional sequence of events. They also allow for errors to be passed up the stack and traced.

> **TIP** The StackTrace begins at the point where an Exception is thrown, not where it is created. This concept makes a difference when you create an Exception and throw it from two different methods.

> **TIP** Exceptions can be particularly useful when you want to throw them from constructors. Constructors do not have a return type, so they have no other way to send information back to the calling method.

+   **TWO TRUTHS AND A LIE: CREATING YOUR OWN Exception CLASSES**
+   1. To create your own Exception that you can throw, you can extend the ApplicationException class or the Exception class.
+   2. In C#, you can throw any object you create if it is appropriate for the application.
+   3. You can throw any type of Exception at any time—both those that are already created as part of C# and those of your own creation.

# RETHROWING AN Exception

When you write a method that catches an Exception, your method does not have to handle the Exception. Instead, you might choose to rethrow the Exception to the method that called your method. Then you can let the calling method handle the problem. Within a catch block, you can rethrow the Exception that was caught by using the keyword throw with no object after it. For example, Figure 9-35 shows a class that contains four methods. In this program, the following sequence of events takes place:

+   1. The Main() method calls MethodA().
+   2. MethodA() calls MethodB().
+   3. MethodB() calls MethodC().