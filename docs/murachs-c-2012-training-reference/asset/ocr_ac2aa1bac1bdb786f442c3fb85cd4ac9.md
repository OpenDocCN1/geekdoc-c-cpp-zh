# # The syntax for a simple try-catch statement

```
try { statements }
catch { statements }
```

# # A try-catch statement

```
try
{
    decimal subtotal = Convert.ToDecimal(txtSubtotal.Text);
    decimal discountPercent = .2m;
    decimal discountAmount = subtotal * discountPercent;
    decimal invoiceTotal = subtotal - discountAmount;
}
catch
{
    MessageBox.Show(
        "Please enter a valid number for the Subtotal field.",
        "Entry Error");
}
```

# # The dialog box that's displayed if an exception occurs

![](bbox=[0.15, 0.4, 0.66, 0.62])

# # Description

+   - You can use a try-catch statement to code an exception handler that catches and handles any exceptions that are thrown.
+   - You can code a try block around any statements that may throw an exception. Then, you can code a catch block that contains the statements to be executed when an exception is thrown in the try block.