
Within the finally block, you can release any resources you have used. The only trouble with this method is that you have to ensure that you close the connection—it is all too easy to forget to add the finally clause, so something less prone to vagaries in coding style might be worthwhile.

In addition, you might open a number of resources (for example, two database connections and a file) within a given method, so the cascade of try . . . catch . . . finally blocks can sometimes become less easy to read. There is, however, another way to guarantee resource cleanup: the using statement.

### Option Two: The using Block Statement

During development of C#, the debate about how .NET uses nondeterministic destruction became very heated. In C++, as soon as an object goes out of scope, its destructor is automatically called. This was great news for designers of resource-based classes because the destructor was the ideal place to close the resource if the user had forgotten to do so. A C++ destructor is called whenever an object goes out of scope—so, for instance, if an exception were raised and not caught, all destructors would be called.

With C# and the other managed languages, there is no concept of automatic, deterministic destruction. Instead, there is the garbage collector, which disposes of resources at some point in the future. What makes this nondeterministic is that you have little say over when this process actually happens. Forgetting to close a database connection could cause all sorts of problems for a .NET executable. Luckily, help is on hand. The following code demonstrates how to use the using clause to ensure that objects that implement the IDisposable interface (see Chapter 14, “Memory Management and Pointers”) are cleared up immediately after the block exits:

```
string source = "server=(local);" +
    "integrated security=SSPI;" +
    "database=Northwind";
using (SqlConnection conn = new SqlConnection(source))
{
    // Open the connection
    conn.Open();
    // Do something useful
}
```

In this instance, the using clause ensures that the database connection is closed, regardless of how the block is exited.

Looking at the IL code for the Dispose method of the connection classes, you can see that all of them check the current state of the connection object; if it is open, the Close method is called. A great tool for browsing .NET assemblies is Reflector (available at http://www.reflector.net). This tool enables you to view the IL code for any .NET method and will also reverse-engineer the IL into C# source code, so you can easily see what a given method is doing.

When programming, you should use at least one of these methods, and probably both. Wherever you acquire resources, it is good practice to use the using statement; even though we all mean to write the Close statement, sometimes we forget, and in the case of mistakes the using clause does the right thing. There is no substitute for good exception handling either, so in most cases it is best to use both methods together, as in the following example:

```
try
{
    using (SqlConnection conn = new SqlConnection(source))
    {
        // Open the connection
        conn.Open();
        // Do something useful
        // Close myself
        conn.Close();
    }
}
catch (SqlException e)
{
    // Log the exception & rethrow
    throw;
}
```

Note that this example called Close, which is not strictly necessary, because the using clause handles that anyway. However, you should ensure that any resources such as these are released as soon as possible—you might have more code in the rest of the block, so there is no point locking a resource unnecessarily.

In addition, if an exception is raised within the using block, the IDisposable.Dispose method will be called on the resource guarded by the using clause, which, in this example, ensures that the database connection is always closed. This produces easier-to-read code, rather than ensuring you close a connection within an exception clause. Note also that the exception is defined as SqlException, rather than the catch-all Exception type—always try to catch as specific an exception as possible, and let all others that are not explicitly handled rise up the execution stack. You really should catch this exception only if your specific data class can handle the error and do something with it.

In conclusion, if you are writing a class that wraps a resource, whatever that resource may be, always implement the IDisposable interface to close the resource. That way, anyone coding with your class can use the using statement and guarantee that the resource will be cleared up.

## Transactions

Often, when more than one update needs to be made to the database, these updates must be performed within the scope of a transaction. It is common in code to find a transaction object being passed around to many methods that update the database; however, since the release of .NET Framework 2.0, the TransactionScope class has been available. This class, found within the System.Transactions assembly, vastly simplifies writing transactional code because you can compose several transactional methods within a transaction scope and the transaction will flow to each of these methods as necessary.

The following sequence of code initiates a transaction on a SQL Server connection:

```
string source = "server=(local);" +
    "integrated security=SSPI;" +
    "database=Northwind";

using (TransactionScope scope = new TransactionScope(TransactionScopeOption.Required))
{
    using (SqlConnection conn = new SqlConnection(source))
    {
        // Do something in SQL

        // Then mark complete
        scope.Complete();
    }
}
```

Here, the transaction is explicitly marked as complete by using the scope.Complete method. In the absence of this call, the transaction will be rolled back so that no changes are made to the database.

When you use a transaction scope, you can choose the isolation level for commands executed within that transaction. The level determines how changes made in one database session are viewed by another. Not all database engines support all of the four levels described in the following table:

| ISOLATION LEVEL | DESCRIPTION |
| :--- | :--- |
| ReadCommitted | This is the default for SQL Server. This level ensures that data written by one transaction will be accessible in a second transaction only after the first transaction is committed. |
| ReadUncommitted | This permits your transaction to read data within the database, even data that has not yet been committed by another transaction. For example, if two users were accessing the same database and the first inserted some data without concluding the transaction (by means of a Commit or rollback), the second user with an isolation level set to ReadUncommitted could read the data. |
| RepeatableRead | This level, which extends the ReadCommitted level, ensures that if the same statement is issued twice within a transaction, regardless of other potential updates made to the database, the same data will always be returned. This level requires extra locks to be held on the data, which could adversely affect performance. This level guarantees that for each row in the initial query, no changes can be made to that data. It does, however, permit “phantom” rows to show up—these are completely new rows that another transaction might have inserted while your transaction was running. |
| Serializable | This is the most “exclusive” transaction level, which, in effect, serializes access to data within the database. With this isolation level, phantom rows can never appear, so a SQL statement issued within a serializable transaction always retrieves the same data. The negative performance impact of a Serializable transaction should not be underestimated—if you don’t absolutely need to use this level of isolation, avoid it. |

The SQL Server default isolation level, ReadCommitted, is a good compromise between data coherence and data availability because fewer locks are required on data than in RepeatableRead or Serializable modes. However, in some situations the isolation level should be increased, and so within .NET you can begin a transaction with a level other than the default. There are no fixed rules as to which level to pick—that comes with experience.

> WARNING If you are currently using a database that does not support transactions, it is well worth changing to a database that does. One of the authors worked as a trusted employee with complete access to the bug database. He thought he typed delete from bug where id=999999, but in fact had typed < rather than =, thereby deleting the entire database of bugs (except for the desired one!). Luckily, the IS team backed up the database on a nightly basis and could restore this, but a rollback command would have been much easier.

## COMMANDS

The “Using Database Connections” section briefly touched on the idea of issuing commands against a database. A command is, in its simplest form, a string of text containing SQL statements to be issued to the database. A command could also be a stored procedure or the name of a table that will return all columns and all rows from that table (in other words, a SELECT *-style clause).

A command can be constructed by passing the SQL clause as a parameter to the constructor of the Command class, as shown in this example:

```
string source = "server=localhost;" +
"integrated security=SSPI;" +
"database=Northwind";
```
