
## The complete syntax for the try-catch statement

```
try { statements }
[catch(MostSpecificException [exceptionName]) { statements }]...
[catch(NextMostSpecificException [exceptionName]) { statements }]...
[catch(LeastSpecificException [exceptionName]) { statements }]
[finally { statements }]
```

## A try-catch statement that catches two specific exceptions

```
try
{
    decimal monthlyInvestment =
        Convert.ToDecimal(txtMonthlyInvestment.Text);
    decimal yearlyInterestRate =
        Convert.ToDecimal(txtInterestRate.Text);
    int years = Convert.ToInt32(txtYears.Text);
}
catch(FormatException) // a specific exception
{
    MessageBox.Show(
        "A format exception has occurred. Please check all entries.",
        "Entry Error");
}
catch(OverflowException) // another specific exception
{
    MessageBox.Show(
        "An overflow exception has occurred. Please enter smaller values.",
        "Entry Error");
}
catch(Exception ex) // all other exceptions
{
    MessageBox.Show(ex.Message, ex.GetType().ToString());
}
finally // this code runs whether or not an exception occurs
{
    PerformCleanup();
}
```

## Description

- You can code one catch block for each type of exception that may occur in the try block. If you code more than one catch block, you must code the catch blocks for the most specific types of exceptions first.
- Since all exceptions are subclasses of the Exception class, a catch block for the Exception class will catch all types of exceptions.
- You can code a finally block after all the catch blocks. The code in this block is executed whether or not an exception occurs. It’s often used to free any system resources.

## How to throw an exception

Now that you've learned how to catch exceptions, you're ready to learn how to throw exceptions from the methods that you code. To do that, you can use the throw statement as shown in figure 7-6. As you can see, you can use this statement either to throw a new exception or to throw an existing exception.

To throw a new exception, you code the throw keyword followed by the new keyword and the name of the exception class you want to create the exception from. (As you'll see later in this book, the new keyword is the keyword that's used to create an object from a class.) When you do that, you can also supply a string argument that provides a brief description of the exception. This argument is assigned to the Message property of the exception. Then, when you handle the exception, you can use the Message property to get this string.

This use of the throw statement is illustrated in the first example in this figure. Here, before performing its calculation, the CalculateFutureValue method checks if the values used in the calculation are less than or equal to zero. If so, an exception that's created from the Exception class is thrown. Both of the throw statements shown here include a string that briefly describes the cause of the exception.

In general, you should throw an exception only when a truly exceptional condition occurs. In the first example, the CalculateFutureValue method can't perform the calculation when it receives a negative number. As a result, this is an exceptional condition, and it makes sense to throw an exception. Another way to handle this situation would be to return a negative decimal value (such as -1.0m) to indicate that the calculation can't be performed. However, throwing an exception allows you to provide a description of the exceptional condition, which is often helpful to other programmers who might want to use this method.

You can also use the throw statement to test an exception handling routine as shown in the second example. Here, the throw statement is coded within the try block of a try-catch statement. Then, when this statement is executed, the code within the catch block is executed so you can be sure that it works properly.

The third example in this figure shows how to throw an existing exception. This technique is useful if you need to catch an exception, perform some processing that partially handles the exception, and then throw the exception again so another exception handler can finish handling the exception. In this case, the ToDecimal method is used within a try block to convert the value the user enters into a text box to a decimal. If the user enters a value that's not a valid decimal, a FormatException is thrown. Then, the catch block catches this exception, moves the focus to the text box, and rethrows the exception. That way, the calling method can also catch the exception and perform some additional processing.

## The syntax for throwing a new exception

```
throw new ExceptionClass(message);
```

## The syntax for throwing an existing exception

```
throw exceptionName;
```

## A method that throws an exception when an exceptional condition occurs

```
private decimal CalculateFutureValue(decimal monthlyInvestment,
    decimal monthlyInterestRate, int months)
{
    if (monthlyInvestment <= 0)
        throw new Exception("Monthly Investment must be greater than 0.");
    if (monthlyInterestRate <= 0)
        throw new Exception("Interest Rate must be greater than 0.");
    .
    .
    .
}
```

## Code that throws an exception for testing purposes

```
try
{
    decimal subtotal = Convert.ToDecimal(txtSubtotal.Text);
    throw new Exception("An unknown exception occurred.");
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message + "\n\n"
    + ex.GetType().ToString() + "\n"
    + ex.StackTrace, "Exception");
}
```

## Code that rethrows an exception

```
try
{
    Convert.ToDecimal(txtSubtotal.Text);
}
catch (FormatException fe)
{
    txtSubtotal.Focus();
    throw fe;
}
```

## When to throw an exception

- When a method encounters a situation where it isn't able to complete its task.
- When you want to generate an exception to test an exception handler.
- When you want to catch the exception, perform some processing, and then throw the exception again.

## Description

- You can use the throw statement to throw a new or existing exception. When you create a new exception, you can specify a string that's assigned to the Message property.

## The Future Value application with exception handling

Figure 7-7 presents an improved version of the Future Value application you saw in the last chapter. As you can see, this version uses structured exception handling to catch any exceptions that might be thrown when the user clicks the Calculate button on the form.

To catch exceptions, all of the statements in the btnCalculate_Click method are coded within a try block. Then, the first catch block handles any format exceptions that are thrown if the user enters data with an invalid numeric format in one of the text boxes. Next, the second catch block handles any overflow exceptions that are thrown if the user enters numbers that are too large. If either of these exceptions is thrown, the code in the catch block displays a dialog box that describes the exception and indicates a corrective action that the user can take.

While the first two catch blocks catch specific exceptions, the third catch block catches all other exceptions. Since the cause of these exceptions isn't known, the application uses the properties and methods of the exception to display some information about the exception in a dialog box. In this case, the name of the exception class is displayed in the title bar of the dialog box, and a brief description of the exception is displayed in the body of the dialog box. That way, the user will be able to provide some information about the exception to the person who is going to fix this bug.

Note that this third catch block can't use e as the name of the exception because e is used for the System.EventArgs parameter. Instead, this catch block uses ex as the name of the Exception object.

Note also that if an exception occurs in the CalculateFutureValue method, the exception isn't caught by that method. As a result, the exception is passed back to the calling method, in this case, btnCalculate_Click. Then, the appropriate catch block in that method handles the exception.
