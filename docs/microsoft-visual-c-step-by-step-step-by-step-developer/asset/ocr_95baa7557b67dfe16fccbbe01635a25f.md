# Throwing exceptions

Suppose you're implementing a method called monthName that accepts a single int argument and returns the name of the corresponding month. For example, monthName(1) returns "January", monthName(2) returns "February", and so on. The question is, what should the method return if the integer argument is less than 1 or greater than 12? The best answer is that the method shouldn't return anything at all. Rather, it should throw an exception.

The .NET class libraries contain lots of exception classes specifically designed for situations such as this. Most often, you'll find that one of these classes describes your exception condition. If not, you can easily create your own exception class, but you need to know a bit more about the C# language before you can do that.

In this case, the existing .NET ArgumentOutOfRangeException class is just right. You can throw an exception by using a throw statement. The following example uses this technique. The monthName method uses a switch expression to convert a month number into a month name:

```
public string monthName(int month) => month switch {
    1 => "January",
    2 => "February",
    ..
    12 => "December",
    _ => throw new ArgumentOutOfRangeException("Bad month")
};
```

The throw statement needs an exception object to throw. This object contains the details of the exception, including any error messages. This example uses an expression that creates a new ArgumentOutOfRangeException object. The object is initialized with a string that populates its Message property by using a constructor. Constructors are covered in detail in Chapter 7, "Creating and managing classes and objects."

In the following exercises, you'll modify the MathOperators project to throw an exception if the user attempts to perform a calculation without selecting an option button for an operator.

![](bbox=[0.071, 0.646, 0.102, 0.686])

> Note This exercise is a little contrived, as any good application design would have a default option button selected initially, but this application is intended to illustrate a point.

# To throw an exception

+   1. Return to Visual Studio 2022.
+   2. On the Debug menu, select Start Debugging.
+   3. In the Left Operand box, type 24. In the Right Operand box, type 36. Then select Calculate.

Nothing appears in the Expression and Result boxes. The fact that you have not selected an operator option is not immediately obvious. It would be useful to write a diagnostic message in the Result box.