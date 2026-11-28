```
{
    if (decimal.TryParse(payRateTextBox.Text, out payRate))
    {
        // Calculate the gross pay.
        grossPay = hours * payRate;

        // Display the gross pay.
        grossPayLabel.Text = grossPay.ToString("c");
    }
    else
    {
        // Invalid pay rate
        ErrorProvider1.SetError(payRateTextBox,
            "Pay rate must be numeric.");
    }
}
else
{
    // Invalid hours
    ErrorProvider1.SetError(hoursTextBox,
        "Hours must be numeric.");
}
)

```

# Using the SelectionStart and SelectionLength Properties to Select Text in a TextBox

Textbox controls have two properties, SelectionStart and SelectionLength, which you can use to make the process of correcting invalid input more convenient for the user. When the user enters an invalid value, you can display an error message and then use these properties to automatically select the invalid input for the user. Then, the user can immediately retype the input without having to use the mouse to select the TextBox.

The SelectionStart and SelectionLength properties can be used in code to automatically select the text in a text box. The SelectionStart property holds the position of the first selected character in the text box. The SelectionLength property holds the number of characters that are selected. For example, assume that nameTextBox is a text box and look at the following code.

```
nameTextBox.Focus();
nameTextBox.SelectionStart = 0;
nameTextBox.SelectionLength = 5;
```

The first statement gives nameTextBox the focus. The second statement establishes that the first character in nameTextBox (which is at position 0) is the first selected character. The next statement establishes that five characters will be selected. Together, the statements cause the first five characters in nameTextBox to be selected.

So, how do you use similar code to select all the text in a TextBox? You use the TextBox's Length property to get the length of the text and assign that value to the TextBox's SelectionLength property. Here is an example:

```
nameTextBox.Focus();
nameTextBox.SelectionStart = 0;
nameTextBox.SelectionLength = nameTextBox.Text.Length;
```

After these statements execute, all the contents of the nameTextBox control are selected. When the user types a key, that keystroke immediately erases all the selected text.