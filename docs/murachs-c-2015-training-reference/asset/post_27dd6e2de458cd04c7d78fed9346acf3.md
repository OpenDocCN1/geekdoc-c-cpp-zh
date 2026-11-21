
### A Mapping Details window that displays the mappings for the Invoice entity

![](img/71238040e6ebdb807ff663de9d2d2b61_792_0.png)

## Description

- To display the mappings for an entity, click on the name of the entity in the Model Browser window or on the design surface to display the mappings in the Mapping Details window.
- The mappings for an entity show the columns in the underlying table or view and the properties in the entity that they map to.
- If a column isn’t mapped to a property, it typically means that the column is a foreign key and that you didn’t check the option to include foreign keys when you created the model.
- To change the mapping for a column, use the drop-down list for the property. To delete a mapping, select <Delete> from the drop-down list.
- You can map an entity to selected rows in a table or view by entering one or more conditions. To do that, select <Add a Condition>, select the column you want the condition based on, select an operator (= or Is), and enter or select a value. You must also delete the entity property that the condition is based on. If the value of a condition is a string, you don’t need to place it in quotes.
- To delete a condition, select <Delete> from the drop-down list for the column.
- If you want to map an entity to more than one table or view, you can click <Add a Table or View> and then select a table or view from the drop-down list that’s displayed.

## How to use LINQ to Entities

LINQ to Entities lets you retrieve data using a syntax that’s similar to the implementations of LINQ that you learned about in chapter 23. When you use LINQ to Entities, however, you work with the classes, properties, and methods of the Entity Data Model. You’ll learn how to do that in the topics that follow.

## How to retrieve data from a single table

To use LINQ to Entities to retrieve data from a single table, you first create an instance of the object context for the Entity Data Model. This is illustrated by the first example in figure 24-8. Here, the first statement creates an instance of the MMABooksEntities context and stores it in a variable named mmaBooks.

Once you’ve done that, you can use the properties of this object to refer to the entity collections in the Entity Data Model that are mapped to tables in the database. The LINQ query expression in the first example shows how this works. Here, the from clause specifies the Invoices property of the object context as the data source for the query. This property returns a collection of Invoice objects. Since the Invoice entity in the Entity Data Model is mapped to the Invoices table in the MMABooks database, this query expression retrieves data from that table and you can see the result displayed in the message box.

If you compare this query expression to the LINQ to Objects query expressions in chapter 23, you’ll see that they’re almost the same. The only real difference is that LINQ to Entities uses the object context instead of an array or collection as the data source.

## How to query across relationships

As you saw earlier in this chapter, if an entity is related to another entity in the Entity Data Model, it contains a navigation property that provides access to the related entity objects. Then, you can use these properties to query across relationships.

This is illustrated by the last example in figure 24-8. Here, the query expression gets data from Invoice objects through the navigation property in the Customer object. To do that, it includes the navigation property as a data source in the from clause. Then, it refers to properties of the Invoice object in the orderby and select clauses.

### A LINQ query that gets data from the Invoices table

### A statement that creates an instance of the object context

```
MMABooksEntities mmaBooks = new MMABooksEntities();
```

### A query expression that retrieves invoices over $200

```
var highInvoices = from invoice in mmaBooks.Invoices
where invoice.InvoiceTotal > 200
orderby invoice.InvoiceTotal descending
select new { invoice.InvoiceID, invoice.InvoiceTotal };
```

### Code that executes the query

```
string displayResult = "Invoice ID\\t\\tInvoice Total\\n";
foreach (var invoice in highInvoices)
{
    displayResult += invoice.InvoiceID + "\\t\\t" +
    invoice.InvoiceTotal.ToString("c") + "\\n";
}
MessageBox.Show(displayResult, "Invoices Over $200");
```

### The resulting message box

![](img/71238040e6ebdb807ff663de9d2d2b61_794_0.png)

### A LINQ query that gets invoice data through the Customer object

```
var invoicesList = from customer in mmaBooks.Customers
from invoice in customer.Invoices
orderby customer.Name, invoice.InvoiceDate
select new { customer.Name, invoice.InvoiceID,
invoice.InvoiceTotal };
```

## Description

- To work with the entities in an Entity Data Model, you create an instance of the object context for the model.
- You can then use LINQ to Entities to query the entities in the Entity Data Model. This version of LINQ has essentially the same syntax that you learned in chapter 23.
- When querying across relationships, you can include a navigation property in the from clause, as shown in the last example above.

## How to load related objects

In addition to using relationships to refer to properties of a related object, you can use them to load related objects. For example, suppose an application lets the user retrieve the data for a selected customer and then displays the customer data along with the invoices for that customer. To do that, the application must load the invoice data as well as the customer data. Figure 24-9 shows three ways you can do that.

The first example in this figure includes the invoices for a customer in the query results. To do that, it includes the Invoices navigation property on the select clause. Notice here that the Single method is used to execute the query. This is done to create a more efficient query, because you know that only a single customer will be returned.

The second example shows how to use the Include method to load related objects. As you can see, you code this method on the data source for the query, and you code a query path as an argument. In most cases, the query path is the name of the navigation property that identifies the related objects to be loaded. Note that when you use this technique, the related objects aren’t included in the query results. Instead, they’re simply loaded into the object context so you can access them later.

You can also load related objects explicitly using the Load method. The technique you use to do that depends on whether you want to load the objects on the one side of a relationship or the many side of a relationship.

The third example in this figure shows how to load the objects on the many side of a relationship. Here, the query that retrieves the Customer object is executed. Then, the IsLoaded property of the collection of Invoice objects that are related to the Customer object checks that the invoices for that customer aren’t already loaded. To do that, the Entry method is used to access the Customer entity, and the Collection property is used to access the collection of related Invoice objects. The use of the IsLoaded property ensures that any existing data isn’t overwritten, and it improves the efficiency of the application. If the invoices haven’t been loaded, the Load method is then used to load them.

The fourth example in this figure shows how to use the Load method to load the related object on the one side of a relationship. In this example, the Customer object for an Invoice object is being loaded. To do that, you use code similar to the code in the third example. The only difference is that you use the Reference property instead of the Collection property to refer to the object on the one side of the relationship.

### A query expression that uses a navigation property to load related objects

```
var customerInvoices = (from customer in mmaBooks.Customers
 where customer.CustomerID == customerID
 select new { customer.Name,
 customer.Invoices }).Single();
```

### A query expression that uses the Include method to load related objects

```
var selectedCustomer =
 (from customer in mmaBooks.Customers.Include("Invoices")
 where customer.CustomerID == customerID
 select customer).Single();
```

### Code that explicitly loads the objects on the many side of a relationship

```
var selectedCustomer = (from customer in mmaBooks.Customers
 where customer.CustomerID == customerID
 select customer).Single();

 if (!mmaBooks.Entry(selectedCustomer).Collection("Invoices").IsLoaded)
 mmaBooks.Entry(selectedCustomer).Collection("Invoices").Load();
```

### Code that explicitly loads the object on the one side of a relationship

```
var selectedInvoice = (from invoice in mmaBooks.Invoices
 where invoice.InvoiceID == invoiceID
 select invoice).Single();

 if (!mmaBooks.Entry(selectedInvoice).Reference("Customer").IsLoaded)
 mmaBooks.Entry(selectedInvoice).Reference("Customer").Load();
```

## Description

- By default, only the entity objects that are specifically requested in a query are loaded into the object context. Related entity objects aren't automatically loaded.
- To load related objects, you can include the navigation property for the relationship in the query results, you can use the Include method with a query path that specifies the related objects to include in the query results, or you can use the Load method to load the related objects explicitly.
- To load the related objects on the many side of an association using the Load method, you use the Entry method of the object context to get the entity object on the one side of the relationship. Then, you use the Collection method of that object to get the entity objects on the many side of the association.
- To load the related objects on the one side of an association using the Load method, you use the Entry method of the object context to get the entity objects on the many side of the association. Then, you use the Reference method of that object to get the entity object on the one side of the association.
- Before you load related objects explicitly, you should use the IsLoaded property to check that the objects aren't already loaded. Otherwise, the current data will be overwritten, which may not be what you want.
- To use the Include or Load method, the query must return an entity type.
