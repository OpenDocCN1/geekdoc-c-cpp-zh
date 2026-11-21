
```
</...Resources>
</...Window>
```

> **Note** The Design View window caches the definitions of controls and other user interface items, and does not always recognize new namespaces that have been added to a form immediately. If this situation causes an error in the Design View window, on the Build menu click **Build Solution**. This will refresh the WPF cache and should clear the errors.

- 13. Modify the definition of the Unit Price GridViewColumn, and apply the converter class to the binding, as shown next in bold type:

```
<GridViewColumn ... Header = "Unit Price" DisplayMemberBinding= "{Binding Path=UnitPrice, Converter={StaticResource priceConverter}}" />
```

You have now laid out the form. Next, you need to write some code to retrieve the data displayed by the form, and you must set the DataContext properties of the suppliersList and productsList controls so that the bindings function correctly.

## Write code to retrieve supplier information and establish the data bindings

- 1. In the SupplierInfo.xaml file, change the definition of the Window element and add a Loaded event method called Window_Loaded. (This is the default name of this method, generated when you click <New Event Handler>.) The XAML code for the Window element should look like this:

```
<Window x:Class="Suppliers.SupplierInfo"
...
Title="Supplier Information" ... Loaded="Window_Loaded">
...
</Window>
```

- 2. In the Code and Text Editor window displaying the SupplierInfo.xaml.cs file, add the following using statements to the list at the top of the file:

```
using System.ComponentModel;
using System.Collections;
```

- 3. Add the three private fields shown next in bold type to the SupplierInfo class:

```
public partial class SupplierInfo : Window
{
private NorthwindEntities northwindContext = null;
private Supplier supplier = null;
private IList productsInfo = null;
} ...
```

You will use the northwindContext variable to connect to the Northwind database and retrieve the data from the Suppliers table. The supplier variable holds the data for the current supplier displayed in the suppliersList control. The productsInfo variable holds the products provided by the currently displayed supplier. It will be bound to the productsList control.

You might be wondering about this definition of the productsInfo variable; after all, you learned in the previous exercise that the Supplier class has an EntityCollection<Product> property that you can use to access the products supplied by a supplier. You can actually bind this EntityCollection<Product> property to the productsList control, but there is one important problem with this approach. I mentioned earlier that the Supplier and Product entity classes indirectly implement the INotifyPropertyChanging and INotifyPropertyChanged interfaces through the EntityObject and StructuralObject classes. When you bind a WPF control to a data source, the control automatically subscribes to the events exposed by these interfaces to update the display when the data changes. However, the EntityCollection<Product> class does not implement these interfaces, so the list view control will not be updated if any products are added to, or removed from, the supplier. (It will be updated if an existing product changes, however, because each item in EntityCollection<Product> is a Product object, which does send the appropriate notifications to the WPF controls to which it is bound.)

- 4. Add the following code shown in bold to the Window_Loaded method:

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    this.northwindContext = new NorthwindEntities();
    suppliersList.DataContext = this.northwindContext.Suppliers;
}
```

When the application starts and loads the window, this code creates a NorthwindEntities variable that connects to the Northwind database. Remember that the Entity Data Model Wizard created this class earlier. The default constructor for this class reads the database connection string from the application configuration file. The method then sets the DataContext property of the suppliersList combo box to the Suppliers ObjectSet collection property of the northwindContext variable. This action resolves the binding for the combo box, and the data template used by this combo box displays the values in the SupplierID, CompanyName, and ContactName for each Supplier object in the collection.

![](img/d9ef2aad03011fc9c19e1bfdac39751d_610_0.png)

> Note If a control is a child of another control—for example a GridViewColumn in a ListView—you need to set the DataContext property only of the parent control. If the DataContext property of a child control is not set, the WPF runtime uses the DataContext of the parent control instead. This technique makes it possible for you to share a data context between several child controls and a parent control.
>
> If the immediate parent control does not have a data context, the WPF runtime examines the grandparent control, and so on, all the way up to the Window control defining the form. If no data context is available, any data bindings for a control are ignored.

- 5. Return to the Design View window. Double-click the suppliersList combo box. This action creates the suppliersList_SelectionChanged event method, which runs whenever the user selects a different item in the combo box.

- 6. In the Code and Text Editor window, add the statements shown next in bold type to the suppliersList_SelectionChanged method:

```
private void suppliersList_SelectionChanged(object sender,
    SelectionChangedEventArgs e)
{
    this.supplier = suppliersList.SelectedItem as Supplier;
    this.northwindContext.LoadProperty<Supplier>(this.supplier, s => s.Products);
    this.productsInfo = ((IListSource)supplier.Products.GetList());
    productsList.DataContext = this.productsInfo;
}
```

This method obtains the currently selected supplier from the combo box and copies the data in the EntityCollection<Product> property for this supplier to the productsInfo variable. The EntityCollection<Product> class implements the IListSource interface, which provides the GetList method for copying the data in the entity set into an IList object. Like LINQ to SQL, any data related to an entity is not retrieved automatically when an entity is instantiated. In this case, this means that whenever the application fetches the data for a Supplier entity from the database, it does not automatically retrieve the data for the products related to that supplier. You saw in Chapter 25 that LINQ to SQL provides the LoadWith method of DataLoadOptions class to specify related data that should be retrieved when a row is read from the database. The Entity Framework provides the generic LoadProperty<T> method of the ObjectContext class, which performs much the same task. The second statement in the preceding code causes the Entity Framework to retrieve the products associated with a supplier each time a supplier is fetched.

Finally, the code sets the DataContext property of the productsList control to this list of products. This statement enables productsList control to display the items in the list of products.

- 7. On the Debug menu, click Start Without Debugging to build and run the application.

When the form runs, it should display the products for the first supplier—Exotic Liquids. The form should look like the following image.

![](img/d9ef2aad03011fc9c19e1bfdac39751d_612_0.png)

- 8. Select a different supplier from the combo box, and verify that the list view displays the products for that supplier. When you have finished browsing the data, close the form and return to Visual Studio 2010.

## Using LINQ to Entities to Query Data

The previous exercise used data binding to fetch and display information through the Entity Framework rather than explicitly creating and running LINQ queries. However, as mentioned previously, you can also retrieve information from a data model built by using the Entity Framework by using LINQ to Entities. The syntax is similar to that of LINQ to SQL, with the principal difference being that you base a LINQ to Entities query on an ObjectQuery<T> object, where T is an EntityType type.

For example, you can retrieve a list of product names from the Products ObjectSet in the NorthwindEntities ObjectContext shown in the previous examples and display them like this:

```
NorthwindEntities northwindContext = new NorthwindEntities();
ObjectQuery<Product> products = northwindContext.Products;

var productNames = from p in products
                   select p.ProductName;

foreach (var name in productNames)
{
    Console.WriteLine("Product name: {0}", name);
}
```

> Note Strictly speaking, the Products property of the NorthwindEntities class has the type ObjectSet<Product>. However, the ObjectSet<T> type inherits from ObjectQuery<T>, so you can safely assign the Products property to an ObjectQuery<Product> variable.
