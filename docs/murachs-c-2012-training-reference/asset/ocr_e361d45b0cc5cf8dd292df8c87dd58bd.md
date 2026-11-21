# Code that checks that an entry has been made

```
if (txtMonthlyInvestment.Text == "")
{
    MessageBox.Show(
        "Monthly Investment is a required field.", "Entry Error");
    txtMonthlyInvestment.Focus();
}
```

# Code that checks an entry for a valid decimal value

```
decimal monthlyInvestment = 0m;
if (!(Decimal.TryParse(txtMonthlyInvestment.Text, out monthlyInvestment)))
{
    MessageBox.Show(
        "Monthly Investment must be a numeric value.", "Entry Error");
    txtMonthlyInvestment.Focus();
}
```

# Code that checks an entry for a valid range

```
decimal monthlyInvestment = Convert.ToDecimal(txtMonthlyInvestment.Text);
if (monthlyInvestment < 0)
{
    MessageBox.Show(
        "Monthly Investment must be greater than 0.", "Entry Error");
    txtMonthlyInvestment.Focus();
}
else if (monthlyInvestment >= 1000)
{
    MessageBox.Show(
        "Monthly Investment must be less than 1,000.", "Entry Error");
    txtMonthlyInvestment.Focus();
}
```

# Description

+   - When a user enters data, that data usually needs to be checked to make sure that it is valid. This is known as _data validation_.
+   - When an entry is invalid, the program needs to display an error message and give the user another chance to enter valid data.
+   - Three common types of validity checking are (1) to make sure that a required entry has been made, (2) to make sure that an entry has a valid numeric format, and (3) to make sure that an entry is within a valid range (known as _range checking_).
+   - To test whether a value has been entered into a text box, you can check whether the Text property of the box is equal to an empty string.
+   - To test whether a text box contains valid numeric data, you can code an if statement with a condition that tests if a TryParse statement that converts the data is successful.
+   - To test whether a value is within an acceptable range, you can use if-else statements.