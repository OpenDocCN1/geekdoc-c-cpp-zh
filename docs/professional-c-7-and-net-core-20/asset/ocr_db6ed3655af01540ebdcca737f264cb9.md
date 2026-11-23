To query only specific types from the hierarchy, you can use the OfType extension method. In the following code snippet, you can see a query to return only payments of type CreditcardPayment (code file TPHWithConventions/Program.cs):

```
```csharp
private static void QuerySample()
{
    using (var context = new BankContext())
    {
        var creditcardPayments = context.Payments.OfType<CreditcardPayment>();
        foreach (var payment in creditcardPayments)
        {
            Console.WriteLine("${payment.Name}, {payment.Amount}*);
        }
    }
}
```
```

Using OfType, EF Core creates a query with a WHERE clause to distinguish records only with a value of CreditcardPayment:

```
```sql
SELECT [p].[PaymentId], [p].[Amount], [p].[Discriminator], [p].[Name],
    [p].[CreditcardNumber]
FROM [Payments] AS [p]
WHERE [p].[Discriminator] = N'CreditcardPayment'
```
```

Of course, with this scenario it also would be possible to invoke the context property CreditcardPayments, which results in the same query.

# # Table per Hierarchy with Fluent API

Using the fluent API, you have more control to define the hierarchy. With this, the Payment class has been stripped off the annotations, and it’s now an abstract type (code file TPHWithFluentAPI/Payment.cs):

```
```csharp
public abstract class Payment
{
    public int PaymentId { get; set; }
    public string Name { get; set; }
    public decimal Amount { get; set; }
}
```
```

The CreditcardPayment and Payment classes look the same as in the previous sample, so they aren’t repeated here. The context is different. The new name of the discriminator is Type. This just should be a column in the Payments table, but it should not show up in the Payment type. The strings Cash and Creditcard should be used to differentiate the model types. For all the strings, the ColumnNames and ColumnValues classes are defined (code file TPHWithFluentAPI/BankContext.cs):

```
```csharp
public static class ColumnNames
{
    public const string Type = nameof(Type);
}

public static class ColumnValues
{
    public const string Cash = nameof(Cash);
    public const string Creditcard = nameof(Creditcard);
}
```
```

This time the context defines just a single property Payments for all the different Payment types. Of course, it would be possible to have specialized properties as well, but in the previous sample this was a necessity. The required schema information for the Name property as well as the Money type for the Amount property is now specified in the method OnModelCreating instead of using annotations. The TPH hierarchy is specified with the HasDiscriminator method. The name of the discriminator is Type, which is also specified as a