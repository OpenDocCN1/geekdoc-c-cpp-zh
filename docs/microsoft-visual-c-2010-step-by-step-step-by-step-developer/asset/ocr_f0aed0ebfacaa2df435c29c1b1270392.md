```
{ FirstName = Jackie, LastName = Blackwell, Country = Canada }
{ FirstName = Elsa, LastName = Leavitt, Country = United Kingdom }
{ FirstName = Eric, LastName = Lang, Country = United Kingdom }
```

> **Note** Remember that collections in memory are not the same as tables in a relational database and that the data they contain is not subject to the same data integrity constraints. In a relational database, it could be acceptable to assume that every customer had a corresponding company and that each company had its own unique address. Collections do not enforce the same level of data integrity, meaning that you could quite easily have a customer referencing a company that does not exist in the _addresses_ array, and you might even have the same company occurring more than once in the _addresses_ array. In these situations, the results that you obtain might be accurate but unexpected. Join operations work best when you fully understand the relationships between the data you are joining.

# Using Query Operators

The preceding sections have shown you many of the features available for querying in-memory data by using the extension methods for the Enumerable class defined in the System.Linq namespace. The syntax makes use of several advanced C# language features, and the resultant code can sometimes be quite hard to understand and maintain. To relieve you of some of this burden, the designers of C# added query operators to the language to enable you to employ LINQ features by using a syntax more akin to SQL.

As you saw in the examples shown earlier in this chapter, you can retrieve the first name for each customer like this:

```
IEnumerable<string> customerFirstNames =
customers.Select(cust => cust.FirstName);
```

You can rephrase this statement by using the from and select query operators, like this:

```
var customerFirstNames = from cust in customers
select cust.FirstName;
```

At compile time, the C# compiler resolves this expression into the corresponding Select method. The from operator defines an alias for the source collection, and the select operator specifies the fields to retrieve by using this alias. The result is an enumerable collection of customer first names. If you are familiar with SQL, notice that the from operator occurs before the select operator.

Continuing in the same vein, to retrieve the first and last name for each customer, you can use the following statement. (You might want to refer to the earlier example of the same statement based on the Select extension method.)

```
var customerNames = from cust in customers
select new { cust.FirstName, cust.LastName };
```