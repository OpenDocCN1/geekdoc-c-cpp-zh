The editProduct method also creates an instance of the ProductForm form. This time, as well as setting the Title property, the code also populates the fields on the form with the information from the currently selected product. When the form is displayed, the user can edit these values. If the user clicks the OK button to close the form, the code in the f button copies the new values back to the currently selected product before activating the Save Changes button. Notice that this time you do not need to update the current item manually in the products list because the Product class notifies the list view control of changes to its data automatically.

+   14. Return to the Design View window displaying the SupplierInfo.xml file. Double-click the Save Changes button to create the click event handler method.

+   15. In the Code and Text Editor window, add the following using statements to the list at the top of the file:

```
using System.Data;
using System.Data.Objects;
```

These namespaces contain many of the types used by the Entity Framework.

+   16. Find the saveChanges_Click method, and add the code shown here in bold type to this method:

```
private void saveChanges_Click(object sender, RoutedEventArgs e)
{
    try
    {
        this.northwindContext.SaveChanges();
        saveChanges.IsEnabled = false;
    }
    catch (OptimisticConcurrencyException)
    {
        this.northwindContext.Refresh(RefreshMode.ClientWins,
            this.northwindContext.SaveChanges());
        this.northwindContext.SaveChanges();
    }
    catch (UpdateException uEx)
    {
        MessageBox.Show(uEx.InnerException.Message, "Error saving changes");
        this.northwindContext.Refresh(RefreshMode.StoreWins,
            northwindContext.Products);
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message, "Error saving changes");
        this.northwindContext.Refresh(RefreshMode.StoreWins,
            Products);
    }
}
```

This method calls the SaveChanges method of the ObjectContext object to send all the changes back to the database. The exception handlers catch any exceptions that might occur. The OptimisticConcurrencyException handler uses the strategy described earlier to refresh the cache and save the changes again. The UpdateException handler