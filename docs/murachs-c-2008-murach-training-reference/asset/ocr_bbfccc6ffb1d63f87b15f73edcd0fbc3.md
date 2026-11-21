# The enhanced Invoice Total form

![](bbox=[0.12, 0.11, 0.35, 0.29])

# The event handler for the Click event of the Calculate button

```
private: System::Void btnCalculate_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    wchar_t customerType = txtCustomerType->Text[0];
    double subtotal = Convert::ToDouble(txtSubtotal->Text);
    double discountPercent = 0;

    if (customerType == 'R')
    {
        if (subtotal < 100)
            discountPercent = 0;
        else if (subtotal >= 100 && subtotal < 250)
            discountPercent = .1;
        else if (subtotal >= 250)
            discountPercent = .25;
    }
    else if (customerType == 'C')
    {
        if (subtotal < 250)
            discountPercent = .2;
        else
            discountPercent = .3;
    }
    else
    {
        discountPercent = .4;
    }

    double discountAmount = subtotal * discountPercent;
    double invoiceTotal = subtotal - discountAmount;

    txtDiscountPercent->Text = discountPercent.ToString("p1");
    txtDiscountAmount->Text = discountAmount.ToString("c");
    txtTotal->Text = invoiceTotal.ToString("c");

    txtCustomerType->Focus();
}
```