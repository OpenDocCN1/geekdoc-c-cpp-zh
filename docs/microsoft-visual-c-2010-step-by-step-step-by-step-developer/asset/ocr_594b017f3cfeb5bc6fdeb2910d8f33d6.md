supplied as parameters into a SOAP message that it transmits to the Web service. When the Web service replies, the information returned is unpacked from the SOAP response and passed back to the client application. In this way, the client application can call a method in a Web service in exactly the same way as it would call a local method.

> **Note** You might have noticed that the interface is tagged with ServiceContractAttribute rather than simply ServiceContract, and the operation is tagged with OperationContractAttribute rather than OperationContract. In fact, all attributes have the Attribute suffix to their name. The C# compiler recognizes this naming convention, and consequently allows you to omit the Attribute suffix in your own code.

+   6. Display the ProductClient.xaml form in the Design View window. Double-click the Calculate Cost button to generate the calcCost_Click event handler method for this button.

+   7. In the Code and Text Editor window, add the following using statements to the list at the top of the ProductClient.xaml.cs file:

```
using ProductClient.ProductInformationService;
using System.ServiceModel;
```

+   8. In the calcCost_Click method, add the following code shown in bold:

```
private void calcCost_Click(object sender, RoutedEventArgs e)
{
    ProductInformationClient proxy = new ProductInformationClient();
}
```

This statement creates an instance of the ProductInformationClient class that your code will use to call the HowMuchWillItCost Web method.

+   9. Add the code shown next in bold to the calcCost_Click method. This code extracts the product ID and the number required from the How Many text box on the form, executes the HowMuchWillItCost Web method by using the proxy object, and then displays the result in the totalCost label.

```
private void calcCost_Click(object sender, RoutedEventArgs e)
{
    ProductInformationClient proxy = new ProductInformationClient();
    try
    {
        int prodId = Int32.Parse(productID.Text);
        int numberRequired = Int32.Parse(howMany.Text);
        decimal cost = proxy.HowMuchWillItCost(prodID, numberRequired);
        totalCost.Content = String.Format("{0:C}", cost);
    }
    catch (Exception ex)
    {
        MessageBox.Show("Error obtaining cost: " + ex.Message,
            "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```