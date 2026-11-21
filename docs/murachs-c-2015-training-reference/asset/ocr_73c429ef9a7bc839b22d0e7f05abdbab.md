# The basic syntax of a lambda expression

```
[(parameterList)] => expression
```

# A lambda expression that tests a condition

# A statement that declares the delegate type at the class level

```
delegate bool compareDel(decimal total);
```

# A statement that defines the lambda expression and assigns it to a variable created from the delegate type

```
compareDel invoiceOver150 = total => total > 150;
```

# Code that executes the lambda expression

```
decimal invoiceTotal = 188.46m;
string invoiceMessage = "";
invoiceMessage += "Invoice Total: " + invoiceTotal.ToString("c") +
"\n" + "Invoice over $150: " +
invoiceOver150(invoiceTotal);
MessageBox.Show(invoiceMessage, "Invoice Test");
```

# The resulting dialog box

![](bbox=[0.146, 0.41, 0.31, 0.53])

# A query that uses extension methods and lambda expressions

```
var invoices = invoiceList
   .Where(i => i.InvoiceTotal > 150)
   .OrderBy(i => i.CustomerID)
   .ThenByDescending(i => i.InvoiceTotal)
   .Select(i => new { i.CustomerID, i.InvoiceTotal });
```

# Description

+   - When a LINQ query is compiled, it’s translated into a method-based query. You can also code method-based queries explicitly, which can make your code more efficient.
+   - To code a method-based query, you use lambda expressions. A lambda expression consists of an unnamed function that evaluates a single expression and returns its value.
+   - Lambda expressions are typically passed as arguments to methods that accept a delegate, which specifies the signature of a method. Many of the LINQ methods accept delegates as parameters as shown above. For more information on delegates, see chapter 13.