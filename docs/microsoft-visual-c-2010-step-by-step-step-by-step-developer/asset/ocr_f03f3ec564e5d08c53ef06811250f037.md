It is obvious to which database you need to connect to retrieve data for a specific table; if IntelliSense does not display your table when you define the LINQ to SQL query, you have picked the wrong DataContext class, and your code will not compile.

# Using LINQ to SQL to Query Order Information

In the following exercise, you will write a version of the console application that you developed in the preceding exercise that prompts the user for a customer ID and displays the details of any orders placed by that customer. You will use LINQ to SQL to retrieve the data. You will then be able to compare LINQ to SQL with the equivalent code written by using ADO.NET.

# Define the Order entity class

+   1. Using Visual Studio 2010, create a new project called LINQOrders by using the Console Application template. Save it in the \Microsoft Press\Visual CSharp Step By Step\Chapter 25 folder under your Documents folder.

+   2. In Solution Explorer, change the name of the file Program.cs to LINQReport.cs. In the Microsoft Visual Studio message box, click Yes to change all references of the Program class to LINQReport.

+   3. On the Project menu, click Add Reference. In the Add Reference dialog box, click the .NET tab, select the System.Data.Linq assembly, and then click OK. This assembly holds the LINQ to SQL types and attributes.

+   4. In the Code and Text Editor window, add the following using statements to the list at the top of the file:

```
using System.Data.Linq;
using System.Data.Linq.Mapping;
using System.Data.SqlClient;
```

+   5. Add the Order entity class to the LINQReport.cs file after the LINQReport class. Tag the Order class with the Table attribute, as follows:

```
[Table(Name = "Orders")]
public class Order
{
}
```

The table is called Orders in the Northwind database. Remember that it is common practice to use the singular noun for the name of an entity class because an entity object represents one row from the database.