
### The second step of the Data Source Configuration Wizard

![](img/71238040e6ebdb807ff663de9d2d2b61_804_0.png)

### Code that binds a combo box to an entity collection

```csharp
cboCustomers.DataSource = mmaBooks.Customers.ToList();
cboCustomers.DisplayMember = "Name";
cboCustomers.ValueMember = "CustomerID";
```

### Code that binds a combo box to the results of a query

```csharp
var customers = from customer in mmaBooks.Customers
                orderby customer.Name
                select new { customer.CustomerID, customer.Name };

cboCustomers.DataSource = customers.ToList();
cboCustomers.DisplayMember = "Name";
cboCustomers.ValueMember = "CustomerID";
```

### A statement that binds a combo box using its binding source

```csharp
customerBindingSource.DataSource = customers.ToList();
```

### Description

- To create an object data source from an Entity Data Model, select the Object option from the first step of the Data Source Configuration Wizard. Then, select the entity type you want to use from the list that’s displayed in the second step.
- You can complex-bind a control such as a combo box or a DataGridView control to an entity collection or to the results of a query by setting the DataSource property of the control or the binding source associated with the control to the collection or results.
- You can use bound controls to display, add, modify, and delete data. Then, you can use the SaveChanges method of the object context to save the changes to the database.

## A Customer Maintenance application

In this chapter, you’ve learned how to create an entity data model, how to use LINQ to Entities to retrieve data from a database, and how to use the Entity Framework to insert, update, and delete data. Now, the Customer Maintenance application that follows will show you how these skills are used in a complete application.

### The user interface

Figure 24-14 displays the user interface for the Customer Maintenance application, which consists of two forms. The Customer Maintenance form lets you add a new customer by clicking the Add button to display the Add Customer form. Or, you can enter a customer ID into the text box and click the Get Customer button to retrieve the data for that customer. Then, you can modify the data for that customer by clicking the Modify button to display the Modify Customer form, or you can delete that customer by clicking the Delete button.

This user interface is similar to the one in the Customer Maintenance application that you saw in chapter 20. But one difference of note is that the Customer Maintenance form in this application displays the state name rather than the state code. That’s possible because of the relationship that’s defined between the Customer and State entities in the Entity Data Model. You’ll see this model in the next figure, and you’ll see how the relationship between the Customer and State entities is used in the code for the Customer Maintenance form.

### The Customer Maintenance Form

![](img/71238040e6ebdb807ff663de9d2d2b61_806_0.png)

### The Add/Modify Customer form

![](img/71238040e6ebdb807ff663de9d2d2b61_806_1.png)

### Description

- To add a new customer, the user clicks the Add button on the Customer Maintenance form to display a blank Add Customer form. Then, the user enters the data for the new customer and clicks the Accept button to return to the Customer Maintenance form.
- To modify the data for an existing customer, the user enters the customer ID and clicks the Get Customer button to display the information for that customer. Then, the user clicks the Modify button to display the Modify Customer form, makes the appropriate modifications, and clicks the Accept button to return to the Customer Maintenance form.
- To delete an existing customer, the user enters the customer ID, clicks the Get Customer button, and then clicks the Delete button.

### The Entity Data Model

At the top of figure 24-15, you can see the Entity Data Model that was created for the Customer Maintenance application by default. In addition to a Customer entity, it includes a State entity. As you’ll see in the code for the Add/Modify Customer form, this entity is used as the source of data for the combo box on the form.

As this diagram shows, the State entity has a one-to-many relationship with the Customer entity. Because of that, this entity includes a navigation property that provides access to the related customers. In addition, the Customer entity includes a navigation property for the State entity that provides access to the state for the customer.

Notice that the name of the navigation property in the Customer entity is State1. That’s because the Customer entity already contains a property named State. To make it easier to understand the code for this application, I changed the names of both of these properties. You can see the result in the second diagram in this figure. Here, the State property has been renamed StateCode, and the State1 navigation property has been renamed State.

Because I left the Pluralize or Singularize Generated Object Names option checked when I created this model with the wizard, the Customer and State entities have been given singular names. Also, the navigation properties have been given plural or singular names, based on whether they refer to a single instance or a collection.

### The code for the MMABooksEntity class

Figure 24-15 also shows the code for the MMABooksEntity class used by this application. It consists of a single statement that creates an instance of the object context. I’ve used a class for this so the object context can be accessed by both the Customer Maintenance and Add/Modify Customer forms. Notice here that the MMABooksEntity class is declared as static. That way, the forms can refer to the object context without instantiating the class.

### The default Entity Data Model for the Customer Maintenance application

![](img/71238040e6ebdb807ff663de9d2d2b61_808_0.png)

### The modified Entity Data Model

![](img/71238040e6ebdb807ff663de9d2d2b61_808_1.png)

### The code for the MMABooksEntity class

```csharp
public static class MMABooksEntity
{
    public static MMABooksEntities mmaBooks = new MMABooksEntities();
}
```

### Description

- The Entity Data Model contains the entity classes that define the entities used by the Customer Maintenance application. These classes correspond with tables in the MMABooks database.
- An association is defined between the Customer class and the State class based on the foreign key that's defined between the two tables in the database.
- The navigation property in the Customer class is named State1 by default because the class already contains a property named State. To make the code for this application easier to follow, the State property has been renamed StateCode and the State1 navigation property has been renamed State.
- The object context that's used by this application is created in the MMABooksEntity class so it's available to both forms. This class is declared as static so an instance of it doesn't need to be created to refer to the object context.

### The code for the Customer Maintenance form

Figure 24-16 displays the code for the Customer Maintenance form. It works much like the code you saw for the application in chapter 20, so I’ll just point out some highlights here.

When the user clicks the Get Customer button, the GetCustomer method is called. It uses a query expression to get the customer with the ID entered by the user. Unlike the other queries you’ve seen in this chapter, this query uses the SingleOrDefault method. This method will return a Customer object if the customer with the specified ID is found. Otherwise, this method will return null.

If the customer is found, the GetCustomer method checks whether the State object for that customer has been loaded. That will be the case if the data for another customer in the same state has already been displayed. If it hasn’t, the Load method is called to load it.

Next, the DisplayCustomer method shown on page 2 of this listing is called to display the data for the selected customer. To do that, it assigns the appropriate properties of the Customer object to the Text properties of the text boxes. The exception is the value that’s assigned to the State text box. In that case, the value is retrieved from the related State object using the navigation property of the Customer object. That’s why the State object for the customer had to be loaded. Then, the StateName property of the State object is assigned to the State text box.

If the user clicks the Add button on the Customer Maintenance form, the Add Customer version of the Add/Modify form is displayed so the user can enter the data for the new customer. Then, if the insert operation is successful, the new Customer object is retrieved from the Add Customer form and displayed on the Customer Maintenance form.

If the user clicks the Modify button, the Modify Customer version of the form is displayed. Then, the processing is determined by the result of that form. If the result is OK, the update operation was successful. If it’s Retry, a concurrency error occurred because the data for the customer changed. As you’ll see in a minute, the Customer object is reloaded when a concurrency error occurs. Then, the updated or reloaded Customer object is retrieved from the Modify Customer form and displayed on the Customer Maintenance form.

If the result of the Modify Customer form is Abort, it indicates that a concurrency error occurred because the customer was deleted. In that case, all the controls on the Customer Maintenance form are cleared.

On page 3, you can see the code that’s executed if the user clicks the Delete button. This code starts by confirming the operation. If it is confirmed, the Remove method of the collection of Customer objects is executed to mark the selected customer for deletion. Then, the SaveChanges method is executed to delete the customer from the database, and the controls on the form are cleared.

If a concurrency error occurs, the Customer object is reloaded with the data in the database. Then, the state of the object is checked to determine if the customer was updated or deleted. If it was deleted, the state of the object is Detached. In that case, a message is displayed and the controls on the form are cleared. If the object was updated, a message is displayed and the current values are displayed on the form.
