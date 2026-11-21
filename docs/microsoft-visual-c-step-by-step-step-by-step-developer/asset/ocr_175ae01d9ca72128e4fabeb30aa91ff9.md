# # Using expression-bodied methods

Some methods can be very simple, performing a single task or returning the results of a calculation without involving any additional logic. C# supports a simplified form for methods that comprise a single expression. These methods can still take parameters and return values, and they operate in the same way as the methods that you have seen so far. The following code examples show simplified versions of the addValues and showResult methods written as expression-bodied methods:

```
int addValues(int leftHandSide, int rightHandSide) => leftHandSide + rightHandSide;
void showResult(int answer) => Console.WriteLine($"The answer is {answer}");
```

The main differences are the use of the => operator to reference the expression that forms the body of the method and the absence of a return statement. The value of the expression is used as the return value; if the expression does not return a value, then the method is void.

There is actually no difference in functionality between using an ordinary method and an expression-bodied method; an expression-bodied method is merely a syntactic convenience. However, you will see examples later in the book where expression-bodied methods can clarify a program by removing lots of extraneous { and } characters, making the code easier to read.

In the following exercise, you'll examine another version of the MathOperators project from Chapter 2. This version has been improved by the careful use of some small methods. Dividing code in this way helps to make it easier to understand and more maintainable.

# ## To examine method definitions

+   1. Start Visual Studio 2022, if it is not already running.

+   2. Open the Methods solution, which is in the \Microsoft Press\VCSBS\Chapter 3\Methods folder in your Documents folder.

+   3. On the Debug menu, select Start Debugging.

Visual Studio 2022 builds and runs the application. It should look the same as the application from Chapter 2.

+   4. Refamiliarize yourself with the application and how it works and then return to Visual Studio.

+   5. On the Debug menu, select Stop Debugging.

+   6. Display the code for MainPage.xaml.cs in the Code and Text Editor window (in Solution Explorer, expand the MainPage.xaml file and then double-click MainPage.xaml.cs).

+   7. In the Code and Text Editor window, locate the addValues method, which looks like this:

```
private int addValues(int leftHandSide, int rightHandSide)
{
    expression.Text = $"({leftHandSide} + {rightHandSide})";
    return leftHandSide + rightHandSide;
}
```