# The code for the Future Value application

```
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

```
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

```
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

```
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