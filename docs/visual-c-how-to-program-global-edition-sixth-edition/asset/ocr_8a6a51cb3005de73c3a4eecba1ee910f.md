```
Please enter an integer numerator: 100
Please enter an integer denominator: 7
Result: 100 / 7 = 14
```

```
Please enter an integer numerator: 100
Please enter an integer denominator: 0
Unhandled Exception: System.DivideByZeroException:
Attempted to divide by zero.
at DivideByZeroExceptionHandling.Main()
in C:\Users\PaulDeitel\Documents\examples\ch13\Fig13_01\
DivideByZeroNoExceptionHandling\DivideByZeroNoExceptionHandling\
DivideByZeroNoExceptionHandling.cs:line 18
```

```
Please enter an integer numerator: 100
Please enter an integer denominator: hello
Unhandled Exception: System.FormatException:
Input string was not in a correct format.
at System.Number.StringToNumber(String str,
NumberStyles options, NumberBuffer& number, NumberFormatInfo info, Boolean parseDecimal)
at System.Number.ParseInt32(String s, NumberStyles style,
NumberFormatInfo info)
at System.Int32.Parse(String s)
at DivideByZeroNoExceptionHandling.Main()
in C:\Users\PaulDeitel\Documents\examples\ch13\Fig13_01\
DivideByZeroNoExceptionHandling\DivideByZeroNoExceptionHandling\
DivideByZeroNoExceptionHandling.cs:line 15
```

Fig. 13.1 | Integer division without exception handling (Part 2 of 2).

# Running the App

In most of our examples, an app appears to run the same regardless of whether you run it by choosing Start Debugging or Start Without Debugging from the Debug menu. As we’ll discuss shortly, the example in Fig. 13.1 might cause exceptions, depending on the user’s input. For this example, we do not wish to debug the app; we simply want to see what happens when errors arise. For this reason, we executed this app with Debug > Start Without Debugging. If an exception occurs during execution, a dialog appears indicating that the app has stopped working. You can simply click Cancel or Close Program to terminate the app. An error message describing the exception that occurred is displayed in the program’s output. We formatted the error messages in Fig. 13.1 for readability. In the first sample execution, the program performs a successful division and runs to completion with no exceptions.

# 13.2.1 Dividing By Zero

In the second sample execution, the user enters 0 as the denominator. Several lines of information are displayed in response to the invalid input. This information—known as a stack trace—includes the exception class’s name (System.DivideByZeroException) in a message indicating the problem that occurred and the path of execution that led to the ex-