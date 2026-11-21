
## Code that checks that an entry has been made

```
if (txtMonthlyInvestment.Text == "")
{
    MessageBox.Show(
        "Monthly Investment is a required field.", "Entry Error");
    txtMonthlyInvestment.Focus();
}
```

## Code that checks an entry for a valid decimal value

```
decimal monthlyInvestment = 0m;
if (!(Decimal.TryParse(txtMonthlyInvestment.Text, out monthlyInvestment)))
{
    MessageBox.Show(
        "Monthly Investment must be a numeric value.", "Entry Error");
    txtMonthlyInvestment.Focus();
}
```

## Code that checks an entry for a valid range

```
decimal monthlyInvestment = Convert.ToDecimal(txtMonthlyInvestment.Text);
if (monthlyInvestment <= 0)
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

## Description

- When a user enters data, that data usually needs to be checked to make sure that it is valid. This is known as *data validation*.
- When an entry is invalid, the program needs to display an error message and give the user another chance to enter valid data.
- Three common types of validity checking are (1) to make sure that a required entry has been made, (2) to make sure that an entry has a valid numeric format, and (3) to make sure that an entry is within a valid range (known as *range checking*).
- To test whether a value has been entered into a text box, you can check whether the Text property of the box is equal to an empty string.
- To test whether a text box contains valid numeric data, you can code an if statement with a condition that tests if a TryParse statement that converts the data is successful.
- To test whether a value is within an acceptable range, you can use if-else statements.

## How to use generic methods to validate an entry

Since it's common to check text boxes for valid data, it often makes sense to create generic methods like the ones shown in figure 7-9 for data validation. These methods perform the same types of validation described in the previous figure, but they work for any text box instead of a specific text box.

In this figure, the IsPresent method checks to make sure the user has entered data in a text box. This method accepts two parameters and returns a Boolean value. The first parameter is a variable that refers to the text box, and the second parameter is a string that contains a name that describes the text box. If the user hasn't entered any characters into the text box, this method displays a dialog box with a message that includes the name parameter. Then, it moves the focus to the text box. Finally, it returns a false value. However, if the user has entered one or more characters, the method returns a true value.

The IsDecimal method accepts the same parameters as the IsPresent method, but it uses an if statement that calls the TryParse method of the Decimal class to check if the value entered by the user is a decimal value. If it isn't, the TryParse method will return a false value and the statements in the else block will be executed. These statements display a dialog box with an appropriate message, move the focus to the text box, and return a false value.

Once you understand how the IsDecimal method works, you can code methods for other numeric types. For example, you can code an IsInt32 method that uses the Int32.TryParse method to check if the user has entered a valid int value.

The IsWithinRange method begins with the same two parameters as the IsPresent and IsDecimal methods, but it includes two additional parameters: min and max. These parameters contain the minimum and maximum values that can be entered into the text box.

The IsWithinRange method begins by converting the value the user entered into the text box to a decimal value. Then, it uses an if statement to check if the decimal value is within the range specified by the min and max parameters. If not, this method displays a dialog box with an appropriate message, moves the focus to the text box, and returns a false value.

Since the IsWithinRange method uses the decimal type, which is the widest (most accurate) numeric data type, this method works with all numeric types. This works because all numeric types can be automatically cast to the decimal type. If, for example, you pass arguments of the int type to the min and max parameters, they will be cast to the decimal type.

The code at the bottom of this figure shows how to call these three methods to make sure a valid decimal value has been entered in the Monthly Investment text box. First, this code calls the IsPresent method to make sure the user has entered one or more characters. Then, it calls the IsDecimal method to make sure the user has entered a string that can be successfully converted to a decimal value. Finally, it calls the IsWithinRange method to make sure that this decimal value is greater than or equal 1 and less than or equal to 1000. If all three methods return a true value, this code displays a dialog box that indicates that the entry is valid.

## A method that checks for a required field

```
public bool IsPresent(TextBox textBox, string name)
{
    if (textBox.Text == "")
    {
        MessageBox.Show(name + " is a required field.", "Entry Error");
        textBox.Focus();
        return false;
    }
    return true;
}
```

## A method that checks for a valid numeric format

```
public bool IsDecimal(TextBox textBox, string name)
{
    decimal number = 0m;
    if (Decimal.TryParse(textBox.Text, out number))
    {
        return true;
    }
    else
    {
        MessageBox.Show(name + " must be a decimal value.", "Entry Error");
        textBox.Focus();
        return false;
    }
}
```

## A method that checks for a valid numeric range

```
public bool IsWithinRange(TextBox textBox, string name,
    decimal min, decimal max)
{
    decimal number = Convert.ToDecimal(textBox.Text);
    if (number < min || number > max)
    {
        MessageBox.Show(name + " must be between " + min.ToString()
            + " and " + max.ToString() + ".", "Entry Error");
        textBox.Focus();
        return false;
    }
    return true;
}
```

## Code that uses these methods to check the validity of one entry

```
if (IsPresent(txtMonthlyInvestment, "Monthly Investment") &&
    IsDecimal(txtMonthlyInvestment, "Monthly Investment") &&
    IsWithinRange(txtMonthlyInvestment, "Monthly Investment", 1, 1000))
{
    MessageBox.Show("Monthly Investment is valid.", "Test");
}
```

## Description

- Since it's common to need to check text boxes for valid data, it often makes sense to create generic methods like these for data validation.

Note that you could also use generic methods like the ones shown in figure 7-9 to check other types of controls for valid data. To do that, the methods would have to accept a Control object rather than a TextBox object so any type of control could be passed to them. Then, an if statement could be used to check the type of control that was passed so the appropriate validation could be done. For example, you could check for a text box like this:

```
if (control.GetType().ToString()
== "System.Windows.Forms.TextBox")...
```

This if statement uses the GetType method to get the type of the control and then converts it to a string. If the string is equal to the string literal shown here, the validation for a text box is performed. Otherwise, any if-else or else clauses that follow can check for other types of controls.

## How to validate multiple entries

Figure 7-10 shows two ways to code a method named IsValidData that validates multiple entries on a form. The methods shown here validate the Monthly Investment and Interest Rate text boxes on the Future Value form using the three methods you saw in figure 7-9. Although these methods only check two text boxes, you can use methods like these to check every entry on a form for validity. That way, all the data validation for the form is coded in one location, which makes the code easy to read and maintain.

The first method in this figure uses a series of if statements to check each of the three conditions. Within each if statement, the Not (!) operator is used to reverse the Boolean value that's returned by each method. For example, if an entry for the Monthly Investment text box is not present, the IsPresent method displays a dialog box and returns a false value. As a result, the rest of the if statements in the method aren't executed.

The second method uses a single return statement to check all the validation conditions. To do this, it returns the result of all the validation conditions connected with the conditional-And operator (&&). Since this operator is a short-circuit operator, the next condition is evaluated only if the previous condition returns a true value. As a result, the validation methods will only be called until the first one returns a false value. Then, that method will display the appropriate dialog box, and the entire IsValidData method will return a false value.

Note that both of these methods call the IsPresent method first, followed by the IsDecimal method, followed by the IsWithinRange method. In this case, IsDecimal must be called before IsWithinRange because IsWithinRange assumes that the text box that's being passed to it contains a valid numeric value. If you pass a text box that contains an invalid numeric value, this method will throw a FormatException or an OverflowException. If you use the IsDecimal method to check the text box for a decimal value first, however, the IsWithinRange method should never throw a FormatException or an OverflowException.
