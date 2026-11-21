
> **Important** Only integer arithmetic directly inside the _checked_ block is subject to overflow checking. For example, if one of the checked statements is a method call, checking does not apply to code that runs in the method that is called.

You can also use the _unchecked_ keyword to create an _unchecked_ block statement. All integer arithmetic in an _unchecked_ block is not checked and never throws an _OverflowException_. For example:

```
int number = int.MaxValue;
unchecked
{
    int wontThrow = number++;
    Console.WriteLine("this will be reached");
}
```

## Writing Checked Expressions

You can also use the _checked_ and _unchecked_ keywords to control overflow checking on integer expressions by preceding just the individual parenthesized expression with the _checked_ or _unchecked_ keyword, as shown in this example:

```
int wontThrow = unchecked(int.MaxValue + 1);
int willThrow = checked(int.MaxValue + 1);
```

The compound operators (such as += and -=) and the increment, ++, and decrement, --, operators are arithmetic operators and can be controlled by using the _checked_ and _unchecked_ keywords. Remember, x += y; is the same as x = x + y.

> **Important** You cannot use the _checked_ and _unchecked_ keywords to control floating-point (noninteger) arithmetic. The _checked_ and _unchecked_ keywords apply only to integer arithmetic using data types such as _int_ and _long_. Floating-point arithmetic never throws _OverflowException_—not even when you divide by 0.0. (The .NET Framework has a representation for infinity.)

In the following exercise, you will see how to perform checked arithmetic when using Visual Studio 2010.

## Use checked expressions

- 1. Return to Visual Studio 2010.
- 2. On the _Debug_ menu, click _Start Without Debugging_.

You will now attempt to multiply two large values.

- 3. Type 9876543 in the left operand text box, type 9876543 in the right operand text box, click the Multiplication button, and then click Calculate.

The value -1195595903 appears in the Result text box on the form. This is a negative value, which cannot possibly be correct. This value is the result of a multiplication operation that silently overflowed the 32-bit limit of the int type.

- 4. Click Quit, and return to the Visual Studio 2010 programming environment.

- 5. In the Code and Text Editor window displaying Window1.xaml.cs, locate the multiplyValues method. It looks like this:

```
private int multiplyValues(int leftHandSide, int rightHandSide)
{
    string Text = leftHandSide.ToString() + " * " + rightHandSide.ToString();
    return leftHandSide * rightHandSide;
}
```

The return statement contains the multiplication operation that is silently overflowing.

- 6. Edit the return statement so that the return value is checked, like this:

```
return checked(leftHandSide * rightHandSide);
```

The multiplication is now checked and will throw an OverflowException rather than silently returning the wrong answer.

- 7. Locate the calculateClick method.

- 8. Add the following catch handler immediately after the existing FormatException catch handler in the calculateClick method:

```
catch (OverflowException oEx)
{
    result.Text = oEx.Message;
}
```

Tip The logic of this catch handler is the same as that for the FormatException catch handler. However, it is still worth keeping these handlers separate rather than simply writing a generic Exception catch handler because you might decide to handle these exceptions differently in the future.

- 9. On the Debug menu, click Start Without Debugging to build and run the application.

- 10. Type 9876543 in the left operand text box, type 9876543 in the right operand text box, click the Multiplication button, and then click Calculate.

The second catch handler successfully catches the OverflowException and displays the message 'Arithmetic operation resulted in an overflow' in the Result text box.

- 11. Click Quit to return to the Visual Studio 2010 programming environment.

## Throwing Exceptions

Suppose you are implementing a method called monthName that accepts a single int argument and returns the name of the corresponding month. For example, monthName(1) returns "January", monthName(2) returns "February", and so on. The question is: What should the method return if the integer argument is less than 1 or greater than 12? The best answer is that the method should return nothing at all; it should throw an exception. The .NET Framework class libraries contain lots of exception classes specifically designed for situations such as this. Most of the time, you will find that one of these classes describes your exceptional condition. (If not, you can easily create your own exception class, but you need to know a bit more about the C# language before you can do that.) In this case, the existing .NET Framework ArgumentOutOfRangeException class is just right. You can throw an exception by using the throw statement, as shown in the following example:

```
public static string monthName(int month)
{
    switch (month)
    {
        case 1 :
            return "January";
        case 2 :
            return "February";
        ...
        case 12 :
            return "December";
        default :
            throw new ArgumentOutOfRangeException("Bad month");
    }
}
```

The throw statement needs an exception object to throw. This object contains the details of the exception, including any error messages. This example uses an expression that creates a new ArgumentOutOfRangeException object. The object is initialized with a string that populates its Message property by using a constructor. Constructors are covered in detail in Chapter 7, "Creating and Managing Classes and Objects."

In the following exercises, you will modify the MathsOperators project to throw an exception if the user attempts to perform a calculation without specifying an operation to perform.

## Throw an exception

- 1. Return to Visual Studio 2010.
- 2. On the Debug menu, click Start Without Debugging.
- 3. Type 24 in the left operand text box, type 36 in the right operand text box, and then click Calculate.

The value 0 appears in the Result text box. The fact that you have not selected an operation option is not immediately obvious. It would be useful to write a diagnostic message in the Result text box.

- 4. Click Quit to return to the Visual Studio 2010 programming environment.

- 5. In the Code and Text Editor window displaying Window1.xaml.cs, locate and examine the doCalculation method. It looks like this:

```
private int doCalculation(int leftHandSide, int rightHandSide) {
    int result = 0;

    if (addition.IsChecked.HasValue && addition.IsChecked.Value)
        result = addValues(leftHandSide, rightHandSide);
    else if (subtraction.IsChecked.HasValue && subtraction.IsChecked.Value)
        result = subtractValues(leftHandSide, rightHandSide);
    else if (multiplication.IsChecked.HasValue && multiplication.IsChecked.Value)
        result = multiplyValues(leftHandSide, rightHandSide);
    else if (division.IsChecked.HasValue && division.IsChecked.Value)
        result = divideValues(leftHandSide, rightHandSide);
    else if (remainder.IsChecked.HasValue && remainder.IsChecked.Value)
        result = remainderValues(leftHandSide, rightHandSide);

    return result;
}
```

The addition, subtraction, multiplication, division, and remainder fields are the buttons that appear on the form. Each button has a property called IsChecked that indicates whether the user has selected it. The IsChecked property is an example of a nullable value, which means it can either contain a specific value or be in an undefined state. (You learn more about nullable values in Chapter 8, "Understanding Values and References.") The IsChecked.HasValue property indicates whether the button is in a defined state, and if it is, the IsChecked.Value property indicates what that state is. The IsChecked.Value property is a Boolean that has the value true if the button is selected or false otherwise. The cascading if statement examines each button in turn to find which one is selected. (The radio buttons are mutually exclusive, so the user can select only one radio button at most.) If none of the buttons are selected, none of the if statements will be true and the result variable will remain at its initial value (0). This variable holds the value that is returned by the method.

You could try to solve the problem by adding one more else statement to the if-else cascade to write a message to the result text box on the form. However, this solution is not a good idea because it is not really the purpose of this method to output messages. It is better to separate the detection and signaling of an error from the catching and handling of that error.

- 6. Add another else statement to the list of if-else statements (immediately before the return statement), and throw an InvalidOperationException exactly as follows:

```
else
    throw new InvalidOperationException("No operator selected");
```

- 7. On the Debug menu, click Start Without Debugging to build and run the application.

- 8. Type 24 in the left operand text box, type 36 in the right operand text box, and then click Calculate.
