12. Return to the CheckoutController.cs file and paste the requestPayment method into the CheckoutController class, as shown in bold in the following:

```
```csharp
public class CheckoutController
{
    public delegate void CheckoutDelegate(Order order);
    public CheckoutDelegate CheckoutProcessing = null;

    private bool requestPayment()
    {
        // Payment processing goes here
        // Payment logic is not implemented in this example
        // Simply return true to indicate payment has been received
        return true;
    }
}
```
```

13. Add the StartCheckoutProcessing method shown here in bold to the CheckoutController class:

```
```csharp
public class CheckoutController
{
    public delegate void CheckoutDelegate(Order order);
    public CheckoutDelegate CheckoutProcessing = null;

    private bool requestPayment()
    {
        ...
    }

    public void StartCheckoutProcessing(Order order)
    {
        // Perform the checkout processing
        if (this.requestPayment())
        {
            if (this.CheckoutProcessing is not null)
                this.CheckoutProcessing(order);
        }
    }
}
```
```

This method provides the checkout functionality previously implemented by the CheckoutButtonClicked method of the MainPage class. It requests payment and then examines the CheckoutProcessing delegate. If this delegate is not null (it refers to one or more methods), it invokes the delegate. Any methods referenced by this delegate will run at this point.

14. In Solution Explorer, in the Delegates project, right-click the References node and then select Add Reference.

15. In the left pane of the Reference Manager – Delegates dialog, select Solution. In the middle pane, select the CheckoutService project. (Leave the other projects selected as well.) Then select OK.