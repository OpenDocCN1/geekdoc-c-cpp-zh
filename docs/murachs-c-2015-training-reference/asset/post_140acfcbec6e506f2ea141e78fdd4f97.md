
## How to provide for concurrency

By default, optimistic concurrency isn't used when you modify or delete a row from a database when you use the Entity Framework. However, Object Services maintains the original values in the rows that you retrieve from the database so you can use optimistic concurrency if you need to. Figure 24-12 shows how to provide for concurrency.

To start, you need to identify the columns that you want to check for concurrency. To do that, you can use the Entity Designer to change the Concurrency Mode property for those columns from None to Fixed. Then, you code the SaveChanges method within the try block of a try-catch statement, and you use the DbUpdateConcurrencyException class to catch any concurrency exceptions that occur. This figure shows two ways you can handle concurrency within the catch block.

First, you can use a technique called store wins. With this technique, the values in the database are reloaded into the entity. Then, the user can make the changes again and resubmit them without a concurrency exception being thrown. The first example in this figure shows how to use store wins. Here, the Entries method of the exception is used to get the entity objects that couldn't be saved to the database. Because this method currently retrieves a single object for DbUpdateConcurrencyException, the Single method is needed to get that object. Then, the Reload method is used to reload the values in the database into the object.

Second, you can use a technique called client wins. With this technique, the original values in the entity object are overwritten with the current values in the database, but the current values in the entity object remain unchanged. That way, if the user resubmits the changes, those changes will override the values in the database without a concurrency exception being thrown.

The second example in this figure shows how to use the client wins technique. To start, you use the Entries and Single methods to get the entity object that couldn't be saved to the database. Then, you use the GetDatabaseValues method of that object to get the current values from the database. Next, you use the OriginalValues property of the entity object to get the original values for the object from the object model. Finally, you use the SetValues method to set the original values of the object to the current values in the database.

In some cases, you'll need to know whether a concurrency exception occurred due to the row being deleted or updated. To do that, you can check the State property of the object after it has been reloaded. If the row was deleted, the value of this property will be EntityState.Detached. This state indicates that the object has been removed from the object context. You'll see how this works in the Customer Maintenance application in this chapter.

### A try-catch statement that uses store wins for concurrency exceptions

```csharp
try
{
    mmaBooks.SaveChanges();
}
catch (DbUpdateConcurrencyException ex)
{
    ex.Entries.Single().Reload();
    ...
}
```

### Code in a catch block that uses client wins for concurrency exceptions

```csharp
catch (DbUpdateConcurrencyException ex)
{
    var entry = ex.Entries.Single();
    entry.OriginalValues.SetValues(entry.GetDatabaseValues());
    ...
}
```

### Checking if a concurrency exception occurred due to the row being deleted

```csharp
if (mmaBooks.Entry(customer).State == EntityState.Detached) ...
```

### Description

- By default, Object Services saves changes made to objects in the object context to the database without checking for concurrency.
- If you want to check columns for concurrency, you can use the Entity Data Model Designer to set the Concurrency Mode property for those columns to Fixed. Then, the original values of the columns will be checked against the current database values to determine if the row has been changed or deleted.
- If an update or delete operation isn't performed because of a concurrency conflict, a DbUpdateConcurrencyException is thrown. To handle this exception, you code the SaveChanges method within the Try block of a try-catch statement, and you include a catch block that catches the DbUpdateConcurrencyException.
- If you want the values in the database to be reloaded into the entity when a concurrency exception occurs, you can use the first technique shown above, called store wins. Then, the user can make changes to the current data and resubmit the changes.
- If you want to be able to overwrite the data in the database with the changes entered by the user, you can use the second technique shown above, called client wins. With this technique, the original values of the entity are set to the current values of the database, but the current values of the entity remain unchanged. Then, the changes can be resubmitted.
- To check whether a concurrency exception occurred due to the row being updated or the row being deleted, you can check the State property of the object after it's reloaded. If the row was deleted, the value of this property will be EntityState.Detached.
- The DbUpdateConcurrencyException class is a member of the System.Data.Entity.Infrastructure namespace.

## How to use bound controls with entities

When you use the Entity Framework, you can bind controls to an entity collection, to the results of a query, and to a data source that's created from an entity class. That's what you'll learn next.

### How to create an object data source

In chapter 18, you learned how to create a data source that retrieves data from a database. When you use the Entity Framework, you can create a data source that retrieves data from an entity class in an Entity Data Model. Figure 24-13 shows you how to create this kind of data source, called an object data source.

First, you start the Data Source Configuration Wizard. To do that, you can right-click in the Data Sources window and select Add New Data Source. Then, you select Object in the first step. Next, you select the entity type you want to use as the data source in the second step, shown at the top of this figure. In this example, I've selected the Customer entity. When you click the Finish button, the Customer data source will be shown in the Data Sources window. After you create an object data source, you can use it to create bound controls.

### How to bind controls

This figure also shows how to bind controls when you use the Entity Framework. To start, you can complex-bind a control to an entity collection as shown in the first example. Here, the first statement sets the DataSource property of a combo box to the entity collection, which is the Customers collection in the mmaBooks object context. Notice that the ToList method of the Customers collection is called so the customer data is retrieved from the database. Then, the second statement sets the DisplayMember property of the combo box so the Name property of the entity will be displayed in the combo box list. Finally, the third statement sets the ValueMember property of the combo box so the value of the CustomerID property of the entity will be used when a name is selected.

When you bind a control to an entity collection, all the rows and columns that the entity is mapped to in the database are retrieved into the object context. If that's not what you want, you can bind the control to the results of a query instead as illustrated in the second example in this figure. Here, only the CustomerID and Name columns are retrieved from the database since these are the only two columns that are used by the combo box.

In the first two examples, the combo box is bound directly to the data source through its DataSource property. If a control is created from an object data source, however, you can bind it to the data source by setting the DataSource property of the binding source for the control. If, for example, the DataSource property of a combo box is set to a binding source named customerBindingSource, you can bind the control as shown in the third example.
