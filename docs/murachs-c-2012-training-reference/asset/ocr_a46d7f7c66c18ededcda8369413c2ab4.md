# The syntax of the from clause

```
```csharp
from [type] elementName in collectionName
```
```

# An example that uses an array of decimals

A statement that gets the data source

```
```csharp
decimal[] salesTotals =
    new decimal[4] {1286.45m, 2433.49m, 2893.85m, 2094.53m};
```
```

A statement that defines the query expression

```
```csharp
var salesList = from sales in salesTotals
                select sales;
```
```

Code that executes the query

```
```csharp
decimal sum = 0;
foreach (var sales in salesList)
    sum += sales;
```
```

# An example that uses a generic list of invoices as the data source

The Invoice class

```
```csharp
public class Invoice
{
    public int InvoiceID { get; set; }
    public int CustomerID { get; set; }
    public DateTime InvoiceDate { get; set; }
    public decimal ProductTotal { get; set; }
    public decimal SalesTax { get; set; }
    public decimal Shipping { get; set; }
    public decimal InvoiceTotal { get; set; }
}
```
```

A statement that gets the data source

```
```csharp
List<Invoice> invoiceList = InvoiceDB.GetInvoices();
```
```

A statement that defines the query expression

```
```csharp
var invoices = from invoice in invoiceList
               select invoice;
```
```

Code that executes the query

```
```csharp
decimal sum = 0;
foreach (var invoice in invoices)
    sum += invoice.InvoiceTotal;
```
```

# Description

+   - The from clause identifies the source of data for a query and declares a range variable that's used to represent each element of the data source.
+   - If the range variable you use in a query expression and the iteration variable you use in the foreach statement that executes the query refer to the same type of elements, you should give them the same name for clarity. Otherwise, you should give them different names to indicate the type of elements they refer to.
+   - The from clause must be the first clause in a query expression. In addition, a query expression must end with a select clause or a group clause.

Figure 23-3 How to identify the data source for a query