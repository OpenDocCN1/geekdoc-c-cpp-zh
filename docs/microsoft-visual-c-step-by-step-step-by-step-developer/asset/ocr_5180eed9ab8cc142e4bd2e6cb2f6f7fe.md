16. Return to the MainPage.xaml.cs file of the Delegates project and add the following using directive to the list at the top of the file:

```
using CheckoutService;
```

17. Add a private variable named checkoutController of type CheckoutController to the MainPage class, and initialize it to null, as shown in bold in the following:

```
public ... class MainPage : ...
{
    ...
    private Auditor auditor = null;
    private Shipper shipper = null;
    private CheckoutController checkoutController = null;
    ...
}
```

18. Locate the MainPage constructor. After the statements that create the Auditor and Shipper components, instantiate the CheckoutController component, as follows in bold:

```
public MainPage()
{
    ...
    this.auditor = new Auditor();
    this.shipper = new Shipper();
    this.checkoutController = new CheckoutController();
}
```

19. After the statement you just entered, add the following statements shown in bold to the constructor:

```
public MainPage()
{
    ...
    this.checkoutController = new CheckoutController();
    this.checkoutController.CheckoutProcessing += this.auditor.AuditOrder;
    this.checkoutController.CheckoutProcessing += this.shipper.ShipOrder;
}
```

This code adds references to the AuditOrder and ShipOrder methods of the Auditor and Shipper objects to the CheckoutProcessing delegate of the CheckoutController object.

20. Find the CheckoutButtonClicked method. In the try block, replace the code that performs the checkout processing (the if statement block) with the statement shown here in bold:

```
private void CheckoutButtonClicked(object sender, RoutedEventArgs e)
{
    try
    {
        // Perform the checkout processing
        this.checkoutController.StartCheckoutProcessing(this.order);
        // Display a summary of the order
    }
    ...
}
```