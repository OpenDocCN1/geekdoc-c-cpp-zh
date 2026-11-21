> With exception handling, a program can continue after dealing with a problem. This is especially important in mission-critical applications. The term mission critical refers to any process that is crucial to an organization.

+   1. You can deliberately generate a `SystemException` by forcing a program to contain an error.
+   2. A program might automatically generate a `System.DivideByZeroException`.
+   3. In C#, when an exception occurs and an `Exception` object is created, you must employ a specific set of exception-handling techniques in order to manage the problem.

# UNDERSTANDING TRADITIONAL ERROR-HANDLING METHODS

Programmers had to deal with error conditions long before object-oriented methods were conceived. For example, dividing by zero is an avoidable error for which programmers always have had to plan. If you simply check a variable’s value with an `if` statement before attempting to divide into another number, you can prevent the creation of an `Exception` object. For example, the following code uses a traditional, non-object-oriented method to check a variable to prevent division by zero:

```
if (gallonsOfGas != 0)
    mpg = milesDriven / gallonsOfGas;
else
    mpg = 0;
```

This code successfully prevents division by zero, but it does not really “handle an exception” because no `Exception` class object is created. The example code illustrates a perfectly legal and reasonable method of preventing division by zero, and it represents the most efficient method of handling the error if you think it will be a frequent problem. Because a program that contains this code does not have to instantiate an `Exception` object every time the user enters a 0 for the value of `gallonsOfGas`, the program saves time and computer memory. (Programmers say this program has little “overhead.”) On the other hand, if you think dividing by zero will be infrequent—that is, the exception to the rule—then the decision will execute many times when it is not needed. In other words, if a user enters 0 for `gallonsOfGas` in only one case out of 1000, then the `if` statement is executed unnecessarily 999 times. In that case, it is more efficient to eliminate the `if` test and instantiate an `Exception` object when needed.