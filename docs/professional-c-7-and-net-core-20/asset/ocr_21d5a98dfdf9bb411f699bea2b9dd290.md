# Creating Explicit Transactions

Instead of using implicitly created transactions, you can also create them explicitly. This gives you the advantage of also having the option to roll back in case some of your business logic fails, and you can combine multiple invocations of SaveChanges within one transaction. To start a transaction that is associated with the DbContext-derived class, you need to invoke the BeginTransaction method of the Database property that is returned from the context instance. The transaction implementation implements the interface IDbContextTransaction. The SQL statements executed against the associated DbContext are enlisted with the transaction. To commit or roll back, you must explicitly invoke the methods Commit or Rollback. In the sample code, Commit is done when the end of the DbContext scope is reached; Rollback is done in cases where an exception occurs (code file TransactionsSample/Program.cs):

```
private static void TwoSaveChangesWithOneTx()
{
    Console.WriteLine(nameof(TwoSaveChangesWithOneTxAsync));
    IDbContextTransaction tx = null;
    try
    {
        using (var context = new MusicContext())
        {
            using (tx = await context.Database.BeginTransaction())
            {
                var card = context.MenuCards.First();
                var m1 = new Menu
                {
                    MenuCard = card.MenuCardId,
                    Text = "added with explicit tx",
                    Price = 99.99m
                };
                context.Menu.Add(m1);
                int records = await context.SaveChanges();
                Console.WriteLine($"{records} records added");
                int highestCardId = context.MenuCards.Max(c => c.MenuCardId);
                var mInvalid = new Menu
                {
                    MenuCard = ++highestCardId,
                    Text = "invalid",
                    Price = 999.99m
                };
                context.Menu.Add(mInvalid);
                records = await context.SaveChanges();
                Console.WriteLine($"{records} records added");
                tx.Commit();
            }
        }
    }
    catch (DbUpdateException ex)
    {
        Console.WriteLine($"{ex.Message}");
        Console.WriteLine($"{ex.InnerException.Message}");
        tx.Rollback();
    }
    Console.WriteLine();
}
```

When you run the application, you can see that no records have been added, although the SaveChanges method was invoked multiple times. The first return of SaveChanges lists one record as being added, but this record is removed based on the Rollback later. Depending on the setting of the isolation level, the