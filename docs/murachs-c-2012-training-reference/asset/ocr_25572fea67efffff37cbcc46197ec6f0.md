# The code for the Validator class

```
public static class Validator
{
    private static string title = "Entry Error";

    public static string Title
    {
        get
        {
            return title;
        }
        set
        {
            title = value;
        }
    }

    public static bool IsPresent(TextBox textBox)
    {
        if (textBox.Text == "")
        {
            MessageBox.Show(textBox.Tag + " is a required field.", Title);
            textBox.Focus();
            return false;
        }
        return true;
    }

    public static bool IsDecimal(TextBox textBox)
    {
        decimal number = 0m;
        if (Decimal.TryParse(textBox.Text, out number))
        {
            return true;
        }
        else
        {
            MessageBox.Show(textBox.Tag + " must be a decimal value.", "Entry Error");
            textBox.Focus();
            return false;
        }
    }
}
```

# Note

+   • The code for the IsInt32 and IsWithinRange methods isn't shown here because these methods aren't used by the Product Maintenance application.