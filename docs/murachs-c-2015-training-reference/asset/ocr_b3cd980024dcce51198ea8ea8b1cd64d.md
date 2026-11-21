# The basic syntax of the join clause

```
join elementName in collectionName on keyName1 equals keyName2
```

# An example that joins data from two generic lists

# The Customer class

```
public class Customer
{
    public int CustomerID { get; set; }
    public string Name { get; set; }
}
```

# Code that gets the two data sources

```
List<Invoice> invoiceList = InvoiceDB.GetInvoices();
List<Customer> customerList = CustomerDB.GetCustomers();
```

# A query expression that joins data from the two data sources

```
var invoices = from invoice in invoiceList
    join customer in customerList
    on invoice.CustomerID equals customer.CustomerID
    where invoice.InvoiceTotal > 150
    orderby customer.Name, invoice.InvoiceTotal descending
    select new { customer.Name, invoice.InvoiceTotal };
```

# Code that executes the query

```
string invoiceDisplay = "Customer Name\t\tInvoice amount\n";
foreach (var invoice in invoices)
{
    invoiceDisplay += invoice.Name + "\t\t";
    invoiceDisplay += invoice.InvoiceTotal.ToString("c") + "\n";
}
MessageBox.Show(invoiceDisplay, "Joined Customer and Invoice Data");
```

![](bbox=[0.15, 0.57, 0.42, 0.76])

# Description

+   - The join clause lets you combine data from two or more data sources based on matching key values. The query results will include only those elements that meet the condition specified by the equals operator.
+   - You can extend the syntax shown above to join data from additional data sources.