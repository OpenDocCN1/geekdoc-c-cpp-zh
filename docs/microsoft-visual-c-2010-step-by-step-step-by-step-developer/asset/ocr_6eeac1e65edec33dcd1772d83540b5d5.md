9. Click Quit to close the window and return to Visual Studio.

10. In the Code and Text Editor window, find the showDoubleValue method.

11. Edit the showDoubleValue method exactly as shown in bold type in the following code:

```
private void showDoubleValue()
{
    double variable;
    variable = 0.42;
    Value.Text = "0.42";
}
```

12. In the Code and Text Editor window, locate the showBoolValue method.

13. Edit the showBoolValue method exactly as follows:

```
private void showBoolValue()
{
    bool variable;
    variable = false;
    Value.Text = "False";
}
```

14. On the Debug menu, click Start Without Debugging.

15. In the Choose a data type list, select the int, double, and bool types. In each case, verify that the correct value is displayed in the Sample value text box.

16. Click Quit to stop the program.

# Using Arithmetic Operators

C# supports the regular arithmetic operations you learned in your childhood: the plus sign (+) for addition, the minus sign (-) for subtraction, the asterisk (*) for multiplication, and the forward slash (/) for division. The symbols +, -, *, and / are called operators because they “operate” on values to create new values. In the following example, the variable moneyPaidToConsultant ends up holding the product of 750 (the daily rate) and 20 (the number of days the consultant was employed):

```
long moneyPaidToConsultant;
moneyPaidToConsultant = 750 * 20;
```

> Note The values that an operator operates on are called operands. In the expression 750 * 20, the * is the operator, and 750 and 20 are the operands.