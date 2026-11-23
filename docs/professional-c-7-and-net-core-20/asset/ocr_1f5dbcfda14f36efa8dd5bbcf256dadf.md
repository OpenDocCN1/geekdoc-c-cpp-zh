```
DisplayTransactionInformation("TX created", tx.TransactionInformation);

try
{
    var b = new Book
    {
        Title = "A Dog in the House",
        Publisher = "Pet Show",
        Isbn = RandomIsbn(),
        ReleaseDate = new DateTime(2018, 11, 24)
    };

    var data = new BookData();
    await data.AddBookAsync(b, tx);

    if (AbortTx())
    {
        throw new ApplicationException("transaction abort by the user");
        tx.Commit();
    }
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
    Console.WriteLine();
    tx.Rollback();
}

DisplayTransactionInformation("TX completed", tx.TransactionInformation);
```

As shown in the following output of the application, the transaction is active and has a local identifier. In addition, the user has chosen to abort the transaction. After the transaction is finished, you can see the aborted state:

```
TX created
Creation time: 7:29:36 PM
Status: Active
Local Id: 09c90c03-3f74-48b2-9247-7607e13b787c:1
Distributed Id: 00000000-0000-0000-0000-000000000000

Abort the transaction (y/n)?
Y
transaction abort by the user
```

With the second output of the application that follows, the transaction is not aborted by the user. The transaction has the status Committed, and the data is written to the database:

```
TX created
Creation time: 7:30:59 PM
Status: Active
Local Id: e60feb38-e9b2-4ede-992d-f9329a63f634:1
Distributed Id: 00000000-0000-0000-0000-000000000000

Abort the transaction (y/n)?
n
TX completed
```