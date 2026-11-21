# Two ways to code the select clause

```
select columnExpression
select new [type] { [PropertyName1 =] columnExpression1
       [, [PropertyName2 =] columnExpression2]... }
```

# An example that selects key values from a sorted list

# The employee sales sorted list

```
SortedList<string, decimal> employeeSales =
    new SortedList<string, decimal>( );
employeeSales.Add( "Anderson", 1286.45m );
employeeSales.Add( "Mendez", 2433.49m );
employeeSales.Add( "Thompson", 2893.85m );
employeeSales.Add( "Wilkinson", 2094.53m );
```

# A query expression that selects the employee names from the list

```
var employeeList = from sales in employeeSales
                   where sales.Value > 2000
                   orderby sales.Value descending
                   select sales.Key;
```

# Code that executes the query

```
string employeeDisplay = "";
foreach ( var employee in employeeList )
    employeeDisplay += employee + "\n";
MessageBox.Show( employeeDisplay, "Sorted Employees With Sales Over $2000" );
```

![](bbox=[0.15, 0.47, 0.44, 0.61])

# A query expression that creates an anonymous type from the list of invoices

```
var invoices = from invoice in invoiceList
               where invoice.InvoiceTotal > 150
               orderby invoice.CustomerID, invoice.InvoiceTotal descending
               select new { invoice.CustomerID, invoice.InvoiceTotal };
```

# Description

+   - The select clause indicates the data you want to return from each element of the query results.
+   - A query that returns anything other than entire source elements is called a projection. Both examples above illustrate projections.
+   - To return two or more fields from each element, you code an object initializer within the select clause. If the object initializer doesn't specify a type, an anonymous type that contains the specified fields as its properties is created.