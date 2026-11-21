+   12. In the getProduct_Click method, add the following code shown in bold:

```
private void getProduct_Click(object sender, RoutedEventArgs e)
{
    try
    {
        ProductClientProxy proxy = new ProductClientProxy();
        Product product = proxy.GetProduct(productID.Text);
        productName.Content = product.ProductName;
        supplierID.Content = product.SupplierID.Value;
        categoryID.Content = product.CategoryID.Value;
        quantityPerUnit.Content = product.QuantityPerUnit;
        unitPrice.Content = String.Format("{0:C}", product.UnitPrice.Value);
        unitsInStock.Content = product.UnitsInStock.Value;
        unitsOnOrder.Content = product.UnitsOnOrder.Value;
        reorderLevel.Content = product.ReorderLevel.Value;
        discontinued.IsChecked = product.Discontinued;
    }
    catch (Exception ex)
    {
        MessageBox.Show("Error fetching product details: " + ex.Message,
            "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
    finally
    {
        if (proxy.State == CommunicationState.Faulted)
        {
            proxy.Abort();
        }
        else
        {
            proxy.Close();
        }
    }
}
```

This code creates an instance of the ProductClientProxy class and uses it to call the GetProduct method in the REST Web service. The data in the Product object returned is displayed in the labels on the form.

+   13. In Solution Explorer, double-click the app.config file. This is the configuration file for the application. It was generated automatically when you created the SOAP Web service proxy in an earlier exercise. It contains a <system.serviceModel> element that describes the endpoint for the SOAP Web service, including the URL that the application should connect to.

+   14. Locate the <client> element, and add the <endpoint> element shown here in bold above the existing <endpoint> section:

```
<client>
    <endpoint address="http://localhost:4600/ProductDetailsService/Service.svc"
        binding="webHttpBinding" contract="ProductDetailsContracts.
    IProductDetails"
        behaviorConfiguration="WebBehavior">
</endpoint>
</client>
```