# # The event handlers for the Invoice Total form

```
```csharp
private void btnCalculate_Click(object sender, EventArgs e)
{
    decimal subtotal = Convert.ToDecimal(txtSubtotal.Text);
    decimal discountPercent = 0m;
    if (subtotal >= 500)
    {
        discountPercent = .2m;
    }
    else if (subtotal >= 250 && subtotal < 500)
    {
        discountPercent = .15m;
    }
    else if (subtotal >= 100 && subtotal < 250)
    {
        discountPercent = .1m;
    }

    decimal discountAmount = subtotal * discountPercent;
    decimal invoiceTotal = subtotal - discountAmount;

    txtDiscountPercent.Text = discountPercent.ToString("p1");
    txtDiscountAmount.Text = discountAmount.ToString("c");
    txtTotal.Text = invoiceTotal.ToString("c");

    txtSubtotal.Focus();
}
```
```

```
```csharp
private void btnExit_Click(object sender, EventArgs e)
{
    this.Close();
}
```
```

# ## Coding rules

+   - Use spaces to separate the words in each statement.
+   - Use exact capitalization for all keywords, class names, object names, variable names, etc.
+   - End each statement with a semicolon.
+   - Each block of code must be enclosed in braces ({}). That includes the block of code that defines the body of a method.

# ## Description

+   - When you double-click the Calculate and Exit buttons in the Form Designer, Visual Studio generates the shaded code shown above. Then, you can enter the rest of the code within the event handlers.
+   - The first event handler for the Invoice Total form is executed when the user clicks the Calculate button. This method calculates and displays the discount percent, discount amount, and total based on the subtotal entered by the user.
+   - The second event handler for the Invoice Total form is executed when the user clicks the Exit button. This method closes the form, which ends the application.