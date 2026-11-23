
## USING TRANSACTIONS

Chapter 25 introduces programming with transactions. With every access of the database using the Entity Framework, a transaction is involved, too. You can use transactions implicitly or create them explicitly with configurations as needed. The sample project used with this section demonstrates transactions in both ways. Here, the menu, MenuCard, and MenuContext classes are used as shown earlier with the MenuSample project.

### Using Implicit Transactions

An invocation of the SaveChanges method automatically resolves to one transaction. If one part of the changes that need to be done fails—for example, because of a database constraint—all the changes already done are rolled back. This is demonstrated with the following code snippet. Here, the first Menu (m1) is created with valid data. A reference to an existing MenuCard is done by supplying the MenuCardId. After the update succeeds, the MenuCard property of the Menu m1 is filled automatically. However, the second Menu created, mInvalid, references an invalid menu card by supplying a MenuCardId that is one value higher than the highest ID available in the database. Because of the defined foreign key relation between MenuCard and Menu, adding this object will fail (code file TransactionsSample/Program.cs):

```csharp
private static void AddTwoRecordsWithOneTx()
{
    Console.WriteLine(nameof(AddTwoRecordsWithOneTx));
    try
    {
        using (var context = new MenuContext())
        {
            var card = context.MenuCards.First();
            var m1 = new Menu
            {
                MenuCardId = card.MenuCardId,
                Text = "added",
                Price = 99.99m
            };
            int highestCardId = context.MenuCards.Max(c => c.MenuCardId);
            var mInvalid = new Menu
            {
                MenuCardId = highestCardId,
                Text = "invalid",
                Price = 999.99m
            };
            context.Menus.AddRange(m1, mInvalid);
            int records = context.SaveChanges();
            Console.WriteLine($"{records} records added");
        }
    }
    catch (DbUpdateException ex)
    {
        Console.WriteLine($"{ex.Message}");
        Console.WriteLine($"{ex.InnerException.Message}");
        Console.WriteLine();
    }
}
```

```
AddTwoRecordsWithOneTx
trying to add one invalid record to the database, this should fail...
An error occurred while updating the entries. See the inner exception for details.
The INSERT statement conflicted with the FOREIGN KEY constraint
"FK_Menu_MenuCards_MenuCardId".
The conflict occurred in database "ProCSharpMenuCards",
table "mc.MenuCards", column 'MenuCardId'.
The statement has been terminated.
```

In case writing the first record to the database should be successful even if the second record write fails, you must invoke the SaveChanges method multiple times as shown in the following code snippet. In the method AddTwoRecordsWithTwoTx, the first invocation of SaveChanges inserts the m1 Menu object, whereas the second invocation tries to insert the mInvalid Menu object (code file TransactionsSample/Program.cs):

```csharp
private static void AddTwoRecordsWithTwoTx()
{
    Console.WriteLine(nameof(AddTwoRecordsWithTwoTx));
    try
    {
        using (var context = new MenuContext())
        {
            var card = context.MenuCards.First();
            var m1 = new Menu
            {
                MenuCardId = card.MenuCardId,
                Text = "added",
                Price = 99.99m
            };
            context.Menus.Add(m1);
            int records = context.SaveChanges();
            Console.WriteLine($"{records} records added");

            int highestCardId = context.MenuCards.Max(c => c.MenuCardId);
            var mInvalid = new Menu
            {
                MenuCardId = highestCardId,
                Text = "invalid",
                Price = 999.99m
            };
            context.Menus.Add(mInvalid);
            records = context.SaveChanges();
            Console.WriteLine($"{records} records added");
        }
    }
    catch (DbUpdateException ex)
    {
        Console.WriteLine($"{ex.Message}");
        Console.WriteLine($"{ex.InnerException.Message}");
    }
    Console.WriteLine();
}
```

When you run the application, adding the first INSERT statement succeeds, but of course the second one results in a DbUpdateException. You can verify the database to see that one record was added this time:

```
AddTwoRecordsWithTwoTx
adding two records with two transactions to the database.
One record should be written, the other not...
An error occurred while updating the entries. See the inner exception for details.
The INSERT statement conflicted with the FOREIGN KEY constraint "FK_Menu_MenuCards_MenuCardId".
The conflict occurred in database "ProCSharpMenuCards",
table "mc.MenuCards", column 'MenuCardId'.
The statement has been terminated.
```

### Creating Explicit Transactions

Instead of using implicitly created transactions, you can also create them explicitly. This gives you the advantage of also having the option to roll back in case some of your business logic fails, and you can combine multiple invocations of SaveChanges within one transaction. To start a transaction that is associated with the DbContext-derived class, you need to invoke the BeginTransaction method of the Database property that is returned from the context instance. The transaction implementation implements the interface IDbContextTransaction. The SQL statements executed against the associated DbContext are enlisted with the transaction. To commit or roll back, you must explicitly invoke the methods Commit or Rollback. In the sample code, Commit is done when the end of the DbContext scope is reached; Rollback is done in cases where an exception occurs (code file TransactionsSample/Program.cs):

```csharp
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
                    MenuCardId = card.MenuCardId,
                    Text = "added with explicit tx",
                    Price = 99.99m
                };
                context.Menus.Add(m1);
                int records = await context.SaveChanges();
                Console.WriteLine($"{records} records added");
                int highestCardId = context.MenuCards.Max(c => c.MenuCardId);
                var mInvalid = new Menu
                {
                    MenuCardId = ++highestCardId,
                    Text = "invalid",
                    Price = 999.99m
                };
                context.Menus.Add(mInvalid);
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

When you run the application, you can see that no records have been added, although the SaveChanges method was invoked multiple times. The first return of SaveChanges lists one record as being added, but this record is removed based on the Rollback later. Depending on the setting of the isolation level, the updated record can only be seen before the rollback was done within the transaction, but not outside the transaction.

```
TwoSaveChangesWithOneTx
using one explicit transaction, writing should roll back...
1 records added
An error occurred while updating the entries. See the inner exception for details.
The INSERT statement conflicted with the FOREIGN KEY constraint
"FK_MenuCards_MenuCards".
The conflict occurred in database "ProCSharpMenuCards",
table "mc.MenuCards", column 'MenuCardId'.
The statement has been terminated.
Rolling back...
```

NOTE With the BeginTransaction method, you can also supply a value for the isolation level to specify the isolation requirements and locks needed in the database. Isolation levels are discussed in Chapter 25.

## MIGRATIONS

You can use EF Core with an existing database (known as “database first”). In many scenarios where EF Core is used, the database already exists. Updates to the database happen independently of the applications, and the application is updated after database changes are done. In such a scenario, EF Core migrations do not help much.

If you create the database with the application, EF Core migrations can be very helpful. As you change your code models, the database can be updated automatically. If your customers each have their own database, and you change the database schema with newer versions of the application, updating customers with older application versions can be a challenge. EF Core migrations can solve this. With migrations you can easily upgrade from version x to version y. The current version of the database is read from the database, and migration has from the version that’s needed with every step to upgrade to the newest version. You also can upgrade or downgrade to a specific version.

You have different options to upgrade the database. Migration can happen directly from the application with upgrade commands. You can also update the database from the command line using a dotnet command. Another option is to create an SQL server script that can be used by the database administrator to update the database.

The sample application to show migrations exists from a .NET Standard library and a .NET Core Web application. Typically, data access code is implemented within a library, and there are some additional command-line options needed to deal with this, that’s why migrations are demonstrated in such a scenario.

### Preparing the Project File

Let’s start with a .NET Standard 2.0 Library. This library contains Menu and MenuCard classes to define the model, MenuConfiguration and MenuCardConfiguration classes to configure the mapping for the corresponding model types by implementing the interface IEntityTypeConfiguration, and the context class MenuContext.

The project file needs to be prepared to not only reference the NuGet packages Microsoft.EntityFrameworkCore and Microsoft.EntityFrameworkCore.SqlServer but also for having the EF
