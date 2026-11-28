```
if (yellowRadioButton.Checked)
{
    this.BackColor = Color.Yellow;
}

private void redRadioButton_CheckedChanged(object sender, EventArgs e)
{
    if (redRadioButton.Checked)
    {
        this.BackColor = Color.Red;
    }
}

private void whiteRadioButton_CheckedChanged(object sender, EventArgs e)
{
    if (whiteRadioButton.Checked)
    {
        this.BackColor = Color.White;
    }
}

private void normalRadioButton_CheckedChanged(object sender, EventArgs e)
{
    if (normalRadioButton.Checked)
    {
        this.BackColor = SystemColors.Control;
    }
}

private void exitButton_Click(object sender, EventArgs e)
{
    // Close the form.
    this.Close();
}
```

# Checkpoint

+   4.26 If several RadioButton controls have been created in the same GroupBox, how many of them may be selected at one time?
+   
+   4.27 If several CheckBox controls have been created in the same GroupBox, how many of them may be selected at one time?
+   
+   4.28 In code, how do you determine whether a RadioButton or a CheckBox control has been selected?

# 4.10 The switch Statement

**CONCEPT:** The switch statement lets the value of a variable or an expression determine which path of execution the program will take.

The switch statement is a multiple-alternative decision structure. It allows you to test the value of a variable or an expression and then use that value to determine which