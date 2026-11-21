
## The code for the Future Value application

```cpp
private: System::Void btnCalculate_Click(System::Object^  sender,
                                         System::EventArgs^  e)
{
    try
    {
        if (IsValidData())
        {
            double monthlyInvestment =
                Convert::ToDouble(txtMonthlyInvestment->Text);
            double yearlyInterestRate =
                Convert::ToDouble(txtInterestRate->Text);
            int years = Convert::ToInt32(txtYears->Text);

            int months = years * 12;
            double monthlyInterestRate = yearlyInterestRate / 12 / 100;
            double futureValue = CalculateFutureValue(
                monthlyInvestment, monthlyInterestRate, months);
            txtFutureValue->Text = futureValue.ToString("N2");
            txtMonthlyInvestment->Focus();
        }
    }
    catch (Exception^ ex)
    {
        MessageBox::Show(ex->Message + "\\n\\n" + ex->GetType()->ToString()
            + "\\n\\n" + ex->StackTrace, "Exception");
    }
}
```

```cpp
public: bool IsValidData()
{
    return
    IsPresent(txtMonthlyInvestment, "Monthly Investment") &&
    IsDouble(txtMonthlyInvestment, "Monthly Investment") &&
    IsWithinRange(txtMonthlyInvestment, "Monthly Investment", 1, 1000) &&
    IsPresent(txtInterestRate, "Yearly Interest Rate") &&
    IsDouble(txtInterestRate, "Yearly Interest Rate") &&
    IsWithinRange(txtInterestRate, "Yearly Interest Rate", 1, 20) &&
    IsPresent(txtYears, "Number of Years") &&
    IsInt32(txtYears, "Number of Years") &&
    IsWithinRange(txtYears, "Number of Years", 1, 40);
}
```

```cpp
public: bool IsPresent(TextBox^ textBox, String^ name)
{
    if (textBox->Text == "")
    {
        MessageBox::Show(name + " is a required field.", "Entry Error");
        textBox->Focus();
        return false;
    }
    return true;
}
```

```cpp
public: bool IsDouble(TextBox^ textBox, String^ name)
{
    try
    {
        Convert::ToDouble(textBox->Text);
        return true;
    }
    catch(FormatException^)
    {
        MessageBox::Show(name + " must be a double value.", "Entry Error");
        textBox->Focus();
        return false;
    }
}
```

```cpp
public: bool IsInt32(TextBox^ textBox, String^ name)
{
    try
    {
        Convert::ToInt32(textBox->Text);
        return true;
    }
    catch(FormatException^)
    {
        MessageBox::Show(name + " must be an integer.", "Entry Error");
        textBox->Focus();
        return false;
    }
}
```

```cpp
public: bool IsWithinRange(TextBox^ textBox, String^ name,
    double min, double max)
{
    double number = Convert::ToDouble(textBox->Text);
    if (number < min || number > max)
    {
        MessageBox::Show(name + " must be between " + min
            + " and " + max + ".", "Entry Error");
        textBox->Focus();
        return false;
    }
    return true;
}
```

```cpp
private: double CalculateFutureValue(double monthlyInvestment,
    double monthlyInterestRate, int months)
{
    double futureValue = 0;
    for (int i = 0; i < months; i++)
    {
        futureValue = (futureValue + monthlyInvestment)
            * (1 + monthlyInterestRate);
    }
    return futureValue;
}
```

## Perspective

In this chapter, you learned how to handle exceptions and validate data so you can code applications that are “bulletproof.” This means that your applications won’t throw unhandled exceptions no matter what data the user enters or how the user works with the user interface. This is an essential feature of any professional application.

But there’s still a lot more for you to learn about the C++ language. So in chapter 9, you’ll learn how to work with arrays and collections. In chapter 9, you’ll learn how to work with dates, and you’ll learn more about working with strings. And in chapter 10, you’ll learn how to develop forms that use other types of controls. When you finish these chapters, you’ll be able to develop applications of considerable complexity.

## Terms

- exception
- throw an exception
- catch an exception
- exception handling
- subclass
- structured exception handling
- try-catch statement
- exception handler
- try block
- catch block
- stack trace
- finally block
- throw statement
- data validation
- range checking

## Exercise 7-1 Enhance the Invoice Total application

This exercise guides you through the process of enhancing the Invoice Total application so it catches any runtime errors and validates the Subtotal entry.

- 1. Open the application that’s in the C:\C++ 2008\Chapter 07\InvoiceTotal directory. This is the version that you worked on in chapter 4.
- 2. Add a try-catch statement to the btnCalculate_Click method so it catches any exception that the Parse method of the Double structure might throw. The catch block should display a dialog box like the one in figure 7-2. Then, test the application to make sure this works correctly.
- 3. Add code to the try block that checks that the user enters a value in the Subtotal text box. If a value isn’t entered, a dialog box should be displayed with a message indicating that Subtotal is a required field. Then, test this enhancement.
- 4. Add code to the try block that range checks the user entry so it’s greater than zero and less than 10,000. If it isn’t, a dialog box should be displayed that specifies the acceptable range. Then, test this enhancement. When you’re satisfied that the application works correctly, close it.

## Exercise 7-2 Enhance the Future Value application

This exercise guides you through the process of enhancing the Future Value application that you worked on in chapter 6.

- 1. Open the application that's in the C:\C++ 2008\Chapter 07\FutureValue directory.
- 2. Add a try-catch statement to the btnCalculate_Click method that catches and handles any FormatException or OverflowException that might occur. These catch blocks should display dialog boxes with appropriate messages. Then, test these enhancements.
- 3. Add another catch block to the try-catch statement that will catch any other exception that might occur. This catch block should display a dialog box that displays the message contained in the exception object, along with the exception type and the stack trace.
- 4. Add a throw statement to the CalculateFutureValue method that throws a new exception of the Exception class regardless of the result of the calculation. This statement will be used to test the enhancements of step 3, and it should specify a generic message that indicates an unknown error. Then, test the application by entering valid values in the three text boxes and clicking the Calculate button. If the exception is thrown and the last catch block works correctly, end the application and comment out the throw statement.
- 5. Code four generic validation methods named IsPresent, IsDouble, IsInt32, and IsWithinRange that test whether a text box contains an entry, a valid double value, a valid int value, and a value within a given range. If the validation is unsuccessful, each method should display a dialog box with a message that includes the name of the text box that's being validated. If you need help in coding these methods, you can refer to figure 7-9.
- 6. Code an IsValidData method that calls the four generic methods you created in step 5 to validate the data the user enters into the three text boxes. Each text box should be tested for three types of invalid data: (1) nothing entered, (2) invalid format, and (3) invalid range. You can use either of the two techniques presented in figure 7-10 to do this.
- 7. Modify the code in the event handler for the Calculate button so it uses the IsValidData method to validate the data before it processes it. Then, test the application to be sure it works correctly. If it does, end the application and comment out the FormatException and OverflowException catch blocks since these exceptions are now prevented by the data validation.
- 8. Do a final test of the application, and close it.
