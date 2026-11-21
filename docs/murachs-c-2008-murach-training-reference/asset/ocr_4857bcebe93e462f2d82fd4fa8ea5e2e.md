# A method with comments

```
```csharp
private: System::Void btnCalculate_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    /**********************************************************************
    * this method calculates the total
    * for an invoice depending on a
    * discount that's based on the subtotal
    ***********************************************************************/

    // get the subtotal amount from the Subtotal text box
    double subtotal = Convert::ToDouble(txtSubtotal->Text);

    // set the discount variable
    // on the value of the subtotal variable
    double discountPercent = 0;
    if (subtotal >= 500)
    {
        discountPercent = .2;
    }
    else if (subtotal >= 250 & subtotal < 500)
    {
        discountPercent = .15;
    }
    else if (subtotal >= 100 & subtotal < 250)
    {
        discountPercent = .1;
    }

    // calculate and assign the values for the
    // discountAmount and invoiceTotal variables
    decimal discountAmount = subtotal * discountPercent;
    decimal invoiceTotal = subtotal - discountAmount;

    // format the values and display them in their text boxes
    txtDiscountPercent->Text = percent format
    discountPercent.ToString("P1"); // with 1 decimal place
    txtDiscountAmount->Text =
    discountAmount.ToString("C"); // currency format
    txtTotal->Text =
    invoiceTotal.ToString("C");

    // move the focus to the Subtotal text box
    txtSubtotal->Focus();
}
```
```

# Description

+   - Comments are used to help document what a program does and what the code within it does.
+   - To code a single-line comment, type // before the comment. You can use this technique to add a comment on its own line or to add a comment at the end of a line.
+   - To code a delimited comment, type /* at the start of the comment and */ at the end. You can also code asterisks to identify the lines in the comment, but that isn't necessary.