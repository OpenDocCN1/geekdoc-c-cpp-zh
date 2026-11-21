> **Important** If you are new to building database applications, you might be wondering why the code creates a SqlParameter object and does not just build a simple SQL statement that embeds the value of the customerId variable, like this:
> 
> `dataCommand.CommandText = "SELECT OrderID, OrderDate, ShippedDate, ShipName, ShipAddress, " + "ShipCity, ShipCountry" + " FROM Orders WHERE CustomerID = " + customerId + "";`
> 
> This approach is phenomenally bad practice because it renders your application vulnerable to SQL injection attacks. Do not write code such as this in your production applications. For a description of what a SQL injection attack is and how dangerous it can be, see the SQL Injection topic in SQL Server Books Online, available at http://msdn2.microsoft.com/en-us/library/ms161953.aspx.

+   4. Add the following statements shown in bold type after the code you just entered:

```
try
{
    ...
    Console.WriteLine("About to find orders for customer {0}\n", customerId);
    SqlDataReader dataReader = dataCommand.ExecuteReader();
}
```

The ExecuteReader method of a SqlCommand object constructs a SqlDataReader object that you can use to fetch the rows identified by the SQL statement. The SqlDataReader class provides the fastest mechanism available (as fast as your network allows) for retrieving data from a SQL Server.

The next task is to iterate through all the orders (if there are any) and display them.

# Fetch data and display orders

+   1. In the Report.cs file, add the while loop shown next in bold type after the statement that creates the SqlDataReader object:

```
try
{
    ...
    while (dataReader.Read())
    { // Code to display the current row
    }
}
```

The Read method of the SqlDataReader class fetches the next row from the database. It returns true if another row was retrieved successfully; otherwise, it returns false, usually because there are no more rows. The while loop you have just entered keeps reading rows from the dataReader variable and finishes when there are no more rows available.