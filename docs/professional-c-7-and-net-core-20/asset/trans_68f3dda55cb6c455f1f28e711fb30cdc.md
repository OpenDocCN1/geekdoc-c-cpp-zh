

```csharp
{
    List<Book> wroxBooks = context.Books
        .Where(b => b.Publisher == "Wrox Press")
        .ToListAsync();

    foreach (var b in wroxBooks)
    {
        Console.WriteLine($"'{b.Title}' ({b.Publisher})");
    }
    Console.WriteLine();
}
```

或使用声明式 LINQ 查询语法：

```csharp
var wroxBooks = await (from b in context.Books
                       where b.Publisher == "Wrox Press"
                       select b).ToListAsync();
```

使用这两种语法变体时，会向数据库发送以下 SQL 语句：

```sql
SELECT [b].[BookId], [b].[Publisher], [b].[Title]
FROM [Books] AS [b]
WHERE [b].[Publisher] = 'Wrox Press'
```

> 注意 LINQ 在第 12 章“语言集成查询”中有详细讨论。

## 更新记录

更新记录可以通过更改已使用上下文加载的对象，并调用 SaveChangesAsync 来轻松实现（代码文件 Intro/Program.cs）：

```csharp
private async Task UpdateBookAsync()
{
    using (var context = new BooksContext())
    {
        int records = 0;
        Book book = await context.Books
            .Where(b => b.Title == "Professional C# 7")
            .FirstOrDefaultAsync();

        if (book != null)
        {
            book.Title = "Professional C# 7 and .NET Core 2.0";
            records = await context.SaveChangesAsync();
        }
        Console.WriteLine($"{records} record updated");
    }
    Console.WriteLine();
}
```

## 删除记录

最后，让我们清理数据库并删除所有记录。你可以通过检索所有记录并调用 Remove 或 RemoveRange 方法，将上下文中对象的状态设置为已删除。此时调用 SaveChangesAsync 方法会从数据库中删除记录，并为每个对象调用 SQL Delete 语句（代码文件 Intro/Program.cs）：

```csharp
private async Task DeleteBooksAsync()
{
    using (var context = new BooksContext())
    {
        var books = context.Books;
        context.Books.RemoveRange(books);

        int records = await context.SaveChangesAsync();
        Console.WriteLine($"'{records}' records deleted");

        Console.WriteLine();
    }
}
```

> **注意** 对象关系映射工具（例如 EF Core）并不适用于所有场景。示例代码中删除所有对象的做法并不高效。与其为每条要删除的记录向数据库发送一条 `DELETE` 语句，不如使用单条 SQL 语句删除所有记录。具体做法在第 25 章“ADO.NET”中有说明。在此类场景下，EF Core 也并非一无是处，因为多条语句可以合并为一条批处理语句，如本章后面“批处理”部分所示。

现在你已经了解了如何添加、查询、更新和删除记录，本章将深入探讨幕后特性，并使用 Entity Framework 进入高级场景。

## 日志记录

若要查看发送到数据库的 SQL 语句，可以在 SQL Server 中打开分析器，在 Visual Studio 中打开 IntelliTrace 事件（调试 ➤ 窗口 ➤ IntelliTrace 事件，这需要 Visual Studio 企业版），或者直接启用日志记录。启用日志记录后，你可以将跟踪信息写入任意位置。

EF Core 内部使用依赖注入容器（使用 Microsoft.Extensions.DependencyInjection），其中已注册 `ILoggerFactory` 接口。你可以访问此接口并注册自己的日志提供程序。

以下代码片段使用 `BooksContext` 注册新日志记录器。首先，使用 `GetInfrastructure` 扩展方法获取上下文的 `IServiceProvider`。该扩展方法定义在命名空间 `Microsoft.EntityFrameworkCore.Infrastructure` 中。通过 `IServiceProvider`，可以从容器中获取已注册的服务，例如 `ILoggerFactory` 接口。EF Core 基础结构使用此接口写入日志信息。借助此接口，你可以添加日志提供程序，例如 `Console` 日志提供程序。该提供程序定义在 NuGet 包 `Microsoft.Extensions.Logging.Console` 中。提供程序为 `ILoggerFactory` 定义了 `AddConsole` 扩展方法，从而轻松将其添加为日志提供程序。此处，日志提供程序已配置为写入信息性日志（代码文件 `Intro/Program.cs`）：

```csharp
private void AddLogging()
{
    using (var context = new BooksContext())
    {
        IServiceProvider provider = context.GetInfrastructure<IServiceProvider>();
        ILoggerFactory loggerFactory = provider.GetService<ILoggerFactory>();
        loggerFactory.AddConsole(LogLevel.Information);
    }
}
```

只需对一个上下文进行此配置。注册是在 EF Core 基础结构中完成的，因此一旦为应用程序配置此设置，每次实例化上下文时都会执行日志记录。例如，之前实现的 `BooksAsync` 查询方法现在会在控制台上显示此日志信息：

```
info: Microsoft.EntityFrameworkCore.Database.Command[20101]
      Executed DbCommand (11ms) [Parameters=[], CommandType='Text',
      SELECT [b].[BookId],
       [b].[Booked],
       [b].[Publisher], [b].[Title]
FROM [Book] AS [b]
WHERE [b].[Publisher] = N'Wrox Press'
```

> 注意 依赖注入和 Microsoft.Extensions.DependencyInjection
> 在第 20 章“依赖注入”中有详细介绍。有关日志记录和诊断的更多信息，
> 请参阅第 29 章“跟踪、日志和分析”。

## 使用依赖注入

EF Core 内置对依赖注入的支持，并且对将 EF Core 与依赖注入容器配合使用也有很好的支持。与其在派生自 DbContext 的类中定义连接和 SQL Server 的使用，不如使用依赖注入框架来注入连接和 SQL Server 选择。

要查看此功能的实际效果，之前的示例已修改为 BooksSampleWithDI 示例项目。

BooksContext 类现在只定义 Books 属性，因此非常简单（代码文件 UsingDependencyInjection/BooksContext.cs）：

```csharp
public class BooksContext : DbContext
{
    public BooksContext(DbContextOptions<BooksContext> options)
        : base(options) { }

    public DbSet<Book> Books { get; set; }
}
```

BooksService 是新类，用于使用 BooksContext。在此，BooksContext 通过构造函数注入。AddBooksAsync 和 ReadBooks 方法与之前示例中的这些方法非常相似，但它们使用 BooksService 类的上下文成员，而不是创建新上下文（代码文件 UsingDependencyInjection/BooksService.cs）：

```csharp
public class BooksService
{
    private readonly BooksContext _booksContext;

    public BooksService(BooksContext context) => _booksContext = context;

    public async Task AddBooksAsync()
    {
        var b1 = new Book
        {
            Title = "Professional C# 6 and .NET Core 1.0",
            Publisher = "Wrox Press"
        };
        var b2 = new Book
        {
            Title = "Professional C# 5.0 and .NET 4.5.1",
            Publisher = "Wrox Press"
        };
        ...
        var b1 = new Book
        {
            Title = "JavaScript for Kids",
            Publisher = "Wrox Press"
        };
        ...
        var b4 = new Book
        {
            Title = "Web Design with HTML and CSS",
            Publisher = "For Dummies"
        };
        booksContext.AddRange(b1, b2, b3, b4);
        int records = await booksContext.SaveChangesAsync();
        Console.WriteLine($"records records added");
    }
    public async Task ReadBooksAsync()
    {
        List<Book> books = await _booksContext.Books.ToListAsync();
        foreach (var b in books)
        {
            Console.WriteLine($"{b.Title} {b.Publisher}");
        }
        Console.WriteLine();
    }
}
```

依赖注入框架的容器在 InitializeServices 方法中初始化。在此，会创建 ServiceCollection 实例，并以瞬时生存期管理将 BooksService 类添加到此集合。这样一来，每次请求此服务时都会实例化 BooksService。要注册 Entity Framework 和 SQL Server，可使用 AddEntityFrameworkSqlServer 和 AddDbContext 扩展方法。AddDbContext 方法需要一个 Action 委托作为参数，其中接收 DbContextOptionsBuilder 参数。使用此 options 参数，可以通过 UseSqlServer 扩展方法配置上下文。这与之前示例中将 SQL Server 与 Entity Framework 注册的功能类似（代码文件 UsingDependencyInjection/Program.cs）：

```csharp
private void InitializeServices()
{
    const string ConnectionString =
        @"server=(localdb)\MSSQLLocalDB;database=Books;trusted_connection=true";
    var services = new ServiceCollection();
    services.AddTransient<IBooksService, BooksService>();
    services.AddEntityFrameworkSqlServer()
        .AddDbContext<BooksContext>(options =>
            options.UseSqlServer(ConnectionString));
    //...
    Container = services.BuildServiceProvider();
}
public ServiceProvider Container { get; private set; }
```

服务的初始化以及 BooksService 的使用均从 Main 方法完成。BooksService 通过调用 IServiceProvider 的 GetService 方法获取（代码文件 UsingDependencyInjection/Program.cs）：

```csharp
static async Task Main()
{
    var p = new Program();
    p.InitializeServices();
    p.ConfigurationLogging();
    var service = p.Container.GetService<BooksService>();
    await service.AddBooksAsync();
    service.ReadBooksAsync();
}
```

运行应用程序时，你可以看到记录已添加到 Books 数据库并从中读取。

