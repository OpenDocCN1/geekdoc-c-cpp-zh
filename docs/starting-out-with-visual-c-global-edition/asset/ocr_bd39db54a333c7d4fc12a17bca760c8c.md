```
```csharp
// Determine the gross pay.
if (hoursWorked > BASE_HOURS)
{
    // Calculate the base pay (without overtime).
    basePay = hourlyPayRate * BASE_HOURS;

    // Calculate the number of overtime hours.
    overtimeHours = hoursWorked - BASE_HOURS;

    // Calculate the overtime pay.
    overtimePay = overtimeHours * hourlyPayRate *
        OT_MULTIPLIER;

    // Calculate the gross pay.
    grossPay = basePay + overtimePay;
}
else
{
    // Calculate the gross pay.
    grossPay = hoursWorked * hourlyPayRate;
}

// Display the gross pay.
grossPayLabel.Text = grossPay.ToString("c");
}
catch (Exception ex)
{
    // Display an error message.
    MessageBox.Show(ex.Message);
}
}
private void clearButton_Click(object sender, EventArgs e)
{
    // Clear the TextBoxes and gross pay label.
    hoursWorkedTextBox.Text = "";
    hourlyPayRateTextBox.Text = "";
    grossPayLabel.Text = "";

    // Reset the focus.
    hoursWorkedTextBox.Focus();
}
private void exitButton_Click(object sender, EventArgs e)
{
    // Close the form.
    this.Close();
}
```
```

# Checkpoint

4.8 Describe how a dual alternative decision structure works.

4.9 In an if-else statement, under what circumstances do the statements that appear after the else clause execute?