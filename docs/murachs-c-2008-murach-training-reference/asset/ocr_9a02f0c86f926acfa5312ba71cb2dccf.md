# The syntax for throwing a new exception

```
throw gcnew ExceptionClass([message]);
```

# The syntax for throwing an existing exception

```
throw exceptionName;
```

# A method that throws an exception when an exceptional condition occurs

```
private: double CalculateFutureValue(double monthlyInvestment,
    double monthlyInterestRate, int months)
{
    if (monthlyInvestment <= 0)
        throw gcnew Exception("Monthly Investment must be greater than 0.");
    if (monthlyInterestRate <= 0)
        throw gcnew Exception("Interest Rate must be greater than 0.");
    .
    .
}
```

# Code that throws an exception for testing purposes

```
try
{
    double subtotal = Convert::ToDouble(txtSubtotal->Text);
    throw gcnew Exception("An unknown exception occurred.");
}
catch (Exception^ ex)
{
    MessageBox::Show(ex->Message + "\n\n"
        + ex->GetType() + "->ToString() + " \n\n"
        + ex->StackTrace, "Exception");
}
```

# Code that rethrows an exception

```
try
{
    Convert::ToDouble(txtSubtotal->Text);
}
catch (FormatException^ fe)
{
    txtSubtotal->Focus();
    throw fe;
}
```

# When to throw an exception

+   - When a method encounters a situation where it isn't able to complete its task.
+   - When you want to generate an exception to test an exception handler.
+   - When you want to catch the exception, perform some processing, and then throw the exception again.

# Description

+   - You can use the throw statement to throw a new or existing exception. When you create a new exception, you can specify a string that's assigned to the Message property.