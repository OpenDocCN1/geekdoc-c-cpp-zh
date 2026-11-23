```
{
    var books = context.Books;
    context.Books.RemoveRange(books);

    int records = await context.SaveChangesAsync();
    Console.WriteLine($"'{records}' records deleted");

    Console.WriteLine();
}
```

> **NOTE** An object-relational mapping tool such as EF Core is not useful with all scenarios. Deleting all objects was not done efficiently with the sample code. Instead of sending a `DELETE` statement to the database for every record to delete, you can delete all records using a single SQL statement. How this can be done is explained in Chapter 25, "ADO.NET." EF Core is not that bad in such scenarios, as multiple statements can be combined into a batch statement, as shown later in the chapter in the section "Batching."

Now that you've seen how to add, query, update, and delete records, this chapter steps into features behind the scenes and gets to advanced scenarios using Entity Framework.

# Logging

To see the SQL statements sent to the database, you can open the profiler with SQL Server, open the IntelliTrace Events in Visual Studio (Debug ➤ Windows ➤ IntelliTrace Events), which requires the Enterprise edition of Visual Studio, or just enable logging. With logging, you can write trace information where you like to.

EF Core internally uses a dependency injection container (using Microsoft.Extensions.DependencyInjection) that has the interface `ILoggerFactory` registered. You can access this interface and register your own logger provider.

The following code snippet uses `BooksContext` to register a new logger. First, the `IServiceProvider` of the context is retrieved using the `GetInfrastructure` extension method. This extension method is defined in the namespace `Microsoft.EntityFrameworkCore.Infrastructure`. Using the `IServiceProvider`, services registered with the container can be retrieved, such as the interface `ILoggerFactory`. This interface is used from the EF Core infrastructure to write log information. With this interface, you can add log providers such as the `Console` log provider. This log provider is defined in the NuGet package `Microsoft.Extensions.Logging.Console`. The provider defines the `AddConsole` extension method to the `ILoggerFactory`, which makes it easy to add it as a log provider. Here, the log provider is configured to write informational logs (code file `Intro/Program.cs`):

```
{
    private void AddLogging()
    {
        using (var context = new BooksContext())
        {
            IServiceProvider provider = context.GetInfrastructure<IServiceProvider>();
            ILoggerFactory loggerFactory = provider.GetService<ILoggerFactory>();
            loggerFactory.AddConsole(LogLevel.Information);
        }
    }
}
```

You need to make this configuration with only one context. The registration is done in the infrastructure of EF Core, thus as soon as this is configured for the application, logging is done with every context instantiated. For example, the query `BooksAsync` method implemented earlier now shows this logging information on the console:

```
info: Microsoft.EntityFrameworkCore.Database.Command[20101]
      Executed DbCommand (11ms) [Parameters=[], CommandType='Text',
```