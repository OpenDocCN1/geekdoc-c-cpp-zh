Once you have retrieved your EntityList<T> object, you can create a LINQ query using the list. LINQ queries are similar to T-SQL or CAML queries, in that they allow you to select items using keywords such as “select,” “from,” “orderby,” “group by,” and “where.” Unlike SQL queries, however, the select statement comes at the end of the statement. A very basic query, such as the one shown here, retrieves all the items from the Customers list:

```
var customerDataSource = from customer in customers
    select customer;
```

The variable customers refers to the entity list that was retrieved from the DataContext object. SharePoint knows that the entity list is a collection of objects of a given type, so you can make whatever variable name you would like to denote a single object from the entity list. In the previous snippet, the variable customer denotes a single object of type Customer in the customers entity list. The “select” statement simply returns the entire list item for each SharePoint list item in the list.

If you would like to return a particular field from the list you selected, and that field has been included in your entity class, you can use IntelliSense to reference it in your code. For example, to return just the Title column from the Customers list, you can execute the following LINQ query:

```
var customerDataSource = from customer in customers
    select customer.Title;
```

In some cases, if you query a list that has a Lookup column that has a Lookup column to another list, IntelliSense will even allow you to select the column names from the joined list in your query. Say you have another list in your SharePoint site called Contacts, and this list has a column called First Name. If you created a Lookup column on your Customers list in SharePoint that pointed to the Contacts list (calling that Contact list content type PrimaryContact), you could actually return columns from both lists in a single LINQ query, like this:

```
var customerDataSource = from customer in customers
    select new { customer.Title,
    customer.PrimaryContact.FirstName };
```

Because you are selecting more than one field, it’s necessary to create a new array of selected fields by using the new keyword.

One of the many ways you might use data you retrieve from your LINQ query is to bind the results of your query directly to a web control that will be rendered in a browser, such as an ASP.NET GridView control. For an example of LINQ to SharePoint used in this way, see the following section of this chapter, “Example: Using LINQ to Query Lists.”

A custom DataContext object is created for you when you use SPMetal to create your entity classes, and you can use it to retrieve strongly typed list objects, instead of retrieving an entity list with a defined type. This presents an alternative way of executing the query you just walked through. When executing a query using your custom DataContext object, you can use an anonymous variable (for which you want to use the “using” keyword to prevent memory leaks) to create your object. If you called your entity class file Site.cs, your custom DataContext object would be called SiteDataContext. (If you’re not sure what your class name is, open up your automatically generated file and view the