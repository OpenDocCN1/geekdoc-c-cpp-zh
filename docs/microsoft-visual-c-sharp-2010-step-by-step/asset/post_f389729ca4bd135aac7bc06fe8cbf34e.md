
## Adding and Deleting Data

> Important The Entity Framework stops and throws the OptimisticConcurrencyException exception when it detects the first conflict. If you have changed multiple rows, subsequent calls to the SaveChanges method might detect further conflicts. Additionally, there is a small possibility that another user might have changed the data between the calls to Refresh and SaveChanges in the OptimisticConcurrencyException exception handler. In a commercial application, you should be prepared to catch this exception as well.

As well as modifying existing data, the Entity Framework enables you to add new items to an ObjectSet collection and remove items from an ObjectSet collection.

When you use the Entity Framework to generate an entity model, the definition of each entity includes a factory method called CreateXXX (where XXX is the name of the entity class), which you can use to create a new entity. This method expects you to provide parameters for each of the mandatory (non-NULL) columns in the underlying database. You can set the values of additional columns by using the properties exposed by the entity class. You add the new entity to an ObjectSet collection by using the AddObject method. To save the new entity to the database, call the SaveChanges method on the ObjectContext object.

The following code example creates a new Product entity and adds it to the list of products in the collection maintained by the NorthwindEntities context object. The code also adds a reference to the new object to the supplier with the SupplierID of 1. (The Add method is provided by the Entity Framework to help maintain the relationships between entities.) The SaveChanges method inserts the new product into the database.

```csharp
NorthwindEntities northwindContext = new NorthwindEntities();
Product newProduct = Product.CreateProduct(0, "Fried Bread", false);
newProduct.UnitPrice = 55;
newProduct.QuantityPerUnit = "10 boxes";
ObjectSet<Product> products = northwindContext.Products;
products.AddObject(newProduct);
Supplier supplier = northwindContext.Suppliers.Single(s => s.SupplierID == 1);
supplier.Products.Add(newProduct);
northwindContext.SaveChanges();
```

> Note In this example, the first parameter to the CreateProduct method is the ProductID. In the Northwind database, the ProductID is an IDENTITY column. When you call SaveChanges, SQL Server generates its own unique value for this column and discards the value that you specified.

Deleting an entity object from an ObjectSet collection is straightforward. You call the DeleteObject method and specify the entity to be deleted. The following code deletes all products with a ProductID greater than or equal to 79. The products are removed from the database when the SaveChanges method runs.

```csharp
NorthwindEntities northwindContext = new NorthwindEntities();
var productList = from p in northwindContext.Products
where p.ProductID >= 79
select p;
ObjectSet<Product> products = northwindContext.Products;
foreach (var product in productList)
{
    products.DeleteObject(product);
}
northwindContext.SaveChanges();
```

Be careful when deleting rows in tables that have relationships to other tables because such deletions can cause referential integrity errors when you update the database. For example, in the Northwind database, if you attempt to delete a supplier that currently supplies products, the update will fail. You must first remove all products from the supplier. You can achieve this by using the Remove method of the Supplier class. (Like the Add method, the Remove method is also provided by the Entity Framework.)

If an error occurs while saving changes after adding or deleting data, the SaveChanges method throws an UpdateException exception. You should be prepared to catch this exception.

You now have enough knowledge to complete the Suppliers application.

## Write code to modify, delete, and create products

- 1. Return to the Suppliers application in Visual Studio 2010, and display the SupplierInfo.xaml file in the Design View window.

- 2. In the XAML pane, modify the definition of the productsList control to trap the KeyDown event and invoke an event method called productsList_KeyDown. (This is the default name of the event method.)

- 3. In the Code and Text Editor window, add the following code shown in bold type to the productsList_KeyDown method:

```csharp
private void productsList_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.Key)
    {
        case Key.Enter: editProduct(this.productsList.SelectedItem as Product);
            break;
        case Key.Insert: addNewProduct();
            break;
        case Key.Delete: deleteProduct(this.productsList.SelectedItem as Product);
            break;
    }
}
```

This method examines the key pressed by the user. If the user presses the Enter key, the code calls the editProduct method, passing in the details of the product as a parameter. If the user presses the Insert key, the code calls the addNewProduct method to create and add a new product to the list for the current supplier, and if the user presses the Delete key, the code calls the deleteProduct method to delete the product. You will write the editProduct, addNewProduct, and deleteProduct methods in the next few steps.

- 4. Return to the Design View window. In the XAML pane, modify the definition of the productsList control to trap the MouseDoubleClick event and invoke an event method called productsList_MouseDoubleClick. (Again, this is the default name of the event method.)

- 5. In the Code and Text Editor window, add the following statement shown in bold type to the productsList_MouseDoubleClick method:

```csharp
private void productsList_MouseDoubleClick(object sender, KeyEventArgs e)
{
    editProduct(this.productsList.SelectedItem as Product);
}
```

This method simply calls the editProduct method. It is a convenience for users, who naturally expect to edit data by double-clicking on it.

- 6. Add the deleteProduct method to the SupplierInfo class, as follows:

```csharp
private void deleteProduct(Product product)
{
    MessageBoxResult response = MessageBox.Show(
        String.Format("Delete {0}?", product.ProductName),
        "Confirm", MessageBoxButton.YesNo,
        MessageBoxImage.Question,
        MessageBoxResult.No);
    if (response == MessageBoxResult.Yes)
    {
        this.northwindContext.Products.DeleteObject(product);
        saveChanges.IsEnabled = true;
    }
}
```

This method prompts the user to confirm that she really does want to delete the currently selected product. The if statement calls the DeleteObject method of the Products ObjectSet collection. Finally, the method activates the saveChanges button. In a later step, you will add functionality to this button to send the changes made to the Products ObjectSet collection back to the database.

- 7. On the Project menu, click Add Class. In the Add New Items – Suppliers dialog box, select the Window (WPF) template, type ProductForm.xaml in the Name box, and then click Add.

There are several approaches you can use for adding and editing products. The columns in the ListView control are read-only text items, but you can create a customized list view that contains text boxes or other controls that enable user input. However, the simplest strategy is to create another form that enables the user to edit or add the details of a product.

- 8. In the Design View window, click the ProductForm form, and in the Properties window, set the ResizeMode property to NoResize, set the Height property to 225, and set the Width property to 515.

- 9. Add three Label controls, three TextBox controls, and two Button controls anywhere on the form. Using the Properties window, set the properties of these controls to the values shown in the following table.

| Control | Property | Value |
|---|---|---|
| label1 | Content | Product Name |
| label1 | Height | 23 |
| label1 | Width | 120 |
| label1 | Margin | 17,20,0,0 |
| label1 | VerticalAlignment | Top |
| label1 | HorizontalAlignment | Left |
| label2 | Content | Quantity Per Unit |
| label2 | Height | 23 |
| label2 | Width | 120 |
| label2 | Margin | 17,60,0,0 |
| label2 | VerticalAlignment | Top |
| label2 | HorizontalAlignment | Left |
| label3 | Content | Unit Price |
| label3 | Height | 23 |
| label3 | Width | 120 |
| label3 | Margin | 17,100,0,0 |
| label3 | VerticalAlignment | Top |
| label3 | HorizontalAlignment | Left |
| textBox1 | Name | productName |
| textBox1 | Height | 21 |
| textBox1 | Width | 340 |
| textBox1 | Margin | 130,24,0,0 |
