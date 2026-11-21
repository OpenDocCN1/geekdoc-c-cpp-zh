do not specify a binding source. WPF binds to an object specified in the DataContext property of the control. (Do not confuse the DataContext property of a control with a DataContext object used by LINQ to SQL to communicate with a database; it is unfortunate that they happen to have the same name.) You will set the DataContext property of the control to an ObjectSet<Supplier> collection object in code.

The ItemTemplate property specifies the template to use to display data retrieved from the binding source. In this case, the suppliersList control will display the SupplierID, CompanyName, and ContactName fields from the binding source.

+   9. Modify the definition of the productsList ListView, and specify the IsSynchronizedWithCurrentItem and ItemsSource properties:

```
<ListView ... Name="productsList" IsSynchronizedWithCurrentItem="True" ItemSource="{Binding}" />
```

The Supplier entity class contains an EntityCollection<Product> property that references the products the supplier can provide. (The EntityCollection<T> class is very similar to the EntitySet<T> class in LINQ to SQL.) You will set the DataContext property of the productsList control to the Products property of the currently selected Supplier object in code. In a later exercise, you will also provide functionality enabling the user to add and remove products. This code will modify the list of products acting as the binding source. Setting the IsSynchronizedWithCurrentItem property to True ensures that the newly created product is selected in the list when the user adds a new one or that an existing item is selected if the user deletes one. (If you set this property to False, when you delete a product, no item in the list will be selected afterwards, which can cause problems in your application if your code attempts to access the currently selected item.)

+   10. Add the ListView.View child element shown next in bold type, which contains a GridView and column definitions, to the productsList control. Be sure to replace the closing delimiter (>) of the ListView element with an ordinary delimiter (> ) and add a terminating </ListView> element.

```
<ListView ... Name="productsList" ... >
    <ListView.View>
        <GridView>
            <GridViewColumns>
                <GridViewColumn Width="75" Header="Product ID">
                    <DisplayMemberBinding="{Binding Path=ProductID}" />
                </GridViewColumn>
                <GridViewColumn Width="225" Header="Name">
                    <DisplayMemberBinding="{Binding Path=ProductName}" />
                </GridViewColumn>
                <GridViewColumn Width="135" Header="Quantity Per Unit">
                    <DisplayMemberBinding="{Binding Path=QuantityPerUnit}" />
                </GridViewColumn>
                <GridViewColumn Width="75" Header="Unit Price">
                    <DisplayMemberBinding="{Binding Path=UnitPrice}" />
                </GridViewColumn>
            </GridViewColumns>
        </GridView>
    </ListView.View>
</ListView>
```