| TRANSACTIONSCOPE MEMBER | DESCRIPTION |
| :--- | :--- |
| RequiresNew | RequiresNew always creates a new transaction. If the outer scope already defines a transaction, the transaction from the inner scope is completely independent. Both transactions can commit or abort independently. |
| Suppress | With Suppress, the scope does not contain an ambient transaction, whether the outer scope contains a transaction. |

The next example defines two scopes. The inner scope is configured to require a new transaction with the option TransactionScopeOption.RequiresNew (code file SystemTransactionSamples/Program.cs):

```
static void NestedScopes()
{
    using (var scope = new TransactionScope())
    {
        Transaction.Current.TransactionCompleted += (sender, e) =>
        DisplayTransactionInformation("TX completed",
        e.Transaction.TransactionInformation);

        DisplayTransactionInformation("Ambient TX created",
        Transaction.Current.TransactionInformation);

        var b = new Book
        {
        Title = "Dogs in the House",
        Publisher = "Pet Show",
        Isbn = RandomIsbn(),
        ReleaseDate = new DateTime(2010, 11, 24)
        };
        var data = new BookData();
        data.AddBook(b);

        using (var scope2 = new
        TransactionScope(TransactionScopeOption.RequiresNew))
        {
        Transaction.Current.TransactionCompleted += (sender, e) =>
        DisplayTransactionInformation("Inner TX completed",
        e.Transaction.TransactionInformation);

        DisplayTransactionInformation("Inner TX scope",
        Transaction.Current.TransactionInformation);

        var b1 = new Book
        {
        Title = "Dogs and Cats in the House",
        Publisher = "Pet Show",
        Isbn = RandomIsbn(),
        ReleaseDate = new DateTime(2021, 11, 24)
        };
        var datal = new BookData();
        datal.AddBook(b1);

        scope2.Complete();
        }

        scope.Complete();
    }
}
```