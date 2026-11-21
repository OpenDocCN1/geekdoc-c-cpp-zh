current supplier displayed in the suppliersList control. The productsInfo variable holds the products provided by the currently displayed supplier. It will be bound to the productsList control.

You might be wondering about this definition of the productsInfo variable; after all, you learned in the previous exercise that the Supplier class has an EntityCollection<Product> property that you can use to access the products supplied by a supplier. You can actually bind this EntityCollection<Product> property to the productsList control, but there is one important problem with this approach. I mentioned earlier that the Supplier and Product entity classes indirectly implement the INotifyPropertyChanging and INotifyPropertyChanged interfaces through the EntityObject and StructuralObject classes. When you bind a WPF control to a data source, the control automatically subscribes to the events exposed by these interfaces to update the display when the data changes. However, the EntityCollection<Product> class does not implement these interfaces, so the list view control will not be updated if any products are added to, or removed from, the supplier. (It will be updated if an existing product changes, however, because each item in EntityCollection<Product> is a Product object, which does send the appropriate notifications to the WPF controls to which it is bound.)

+   4. Add the following code shown in bold to the Window_Loaded method:

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    this.northwindContext = new NorthwindEntities();
    suppliersList.DataContext = this.northwindContext.Suppliers;
}
```

When the application starts and loads the window, this code creates a NorthwindEntities variable that connects to the Northwind database. Remember that the Entity Data Model Wizard created this class earlier. The default constructor for this class reads the database connection string from the application configuration file. The method then sets the DataContext property of the suppliersList combo box to the Suppliers ObjectSet collection property of the northwindContext variable. This action resolves the binding for the combo box, and the data template used by this combo box displays the values in the SupplierID, CompanyName, and ContactName for each Supplier object in the collection.

> Note If a control is a child of another control—for example a GridViewColumn in a ListView—you need to set the DataContext property only of the parent control. If the DataContext property of a child control is not set, the WPF runtime uses the DataContext of the parent control instead. This technique makes it possible for you to share a data context between several child controls and a parent control.
> 
> If the immediate parent control does not have a data context, the WPF runtime examines the grandparent control, and so on, all the way up to the Window control defining the form. If no data context is available, any data bindings for a control are ignored.