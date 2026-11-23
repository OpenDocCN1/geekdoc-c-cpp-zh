

```
System.ComponentModel.DataAnnotations
System.ComponentModel.DataAnnotations.Schema
System.Linq
System.Threading.Tasks
```

## 创建模型

用于访问 Books 数据库的示例应用程序 BookSample 是一个 .NET Core 控制台应用程序。使用此应用程序时，类 Book 是一个定义三个属性的简单实体类型。BookId 属性映射到表的主键，Title 属性映射到 Title 列，Publisher 属性映射到 Publisher 列。对于 Title 属性，应用了 Required 特性，因为映射列在数据库中定义为 NOT NULL。使用 StringLength 特性将 Title 和 Publisher 属性的长度应用到 Books 表。这也与数据库中的列相对应。要将类型映射到 Books 表，需在类型上应用 Table 特性（代码文件 Intro/EFCore.cs）：

```
[Table("Books")]
public class Book
{
    public int BookId { get; set; }
    [Required]
    [StringLength(50)]
    public string Title { get; set; }
    [StringLength(30)]
    public string Publisher { get; set; }
}
```

## 约定、特性和 Fluent API

EF Core 使用三个概念来定义模型：约定、特性和 Fluent API。使用约定时，某些操作会自动发生。例如，将 int 或 Guid 类型的属性命名为以 Id 结尾，会将该属性映射到主键。

可以使用特性（即指定特性）来覆盖约定。前面的示例使用了 Table 特性将 Book 类型映射到 Books 表。还有一个用于映射到表的约定：即使用上下文的属性名。创建上下文将在下一节中介绍。并非每个特性都有对应的约定。Required 和 StringLength 特性也已被使用。特性比约定更强大；你可以做更多事情。

除了使用特性，你还可以使用 Fluent API，这意味着配置是通过代码而非特性来完成的。使用 Fluent API 时，方法的返回值可用于调用下一个方法。EF Core 的 Fluent API 比特性更强大；你可以做更多事情。Fluent API 将在本章后面的“创建模型”部分中介绍。

## 创建上下文

通过创建 BooksContext 类来关联 Book 表与数据库。该类派生自基类 DbContext。BooksContext 类定义了类型为 DbSet<Book> 的 Books 属性。该类允许创建查询并添加 Book 实例以存储到数据库中。要定义连接字符串，可以重写 DbContext 的 OnConfiguring 方法。在此，UseSqlServer 扩展方法将上下文映射到 SQL Server 数据库（代码文件 BooksSample/BooksContext.cs）：

```
public class BooksContext : DbContext
{
    private const string ConnectionString =
        @"server=(localdb)\MSSQLLocalDB;database=WroxBooks;" +
        "@trusted_connection=true";
    public DbSet<Book> Books { get; set; }
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        base.OnConfiguring(optionsBuilder);
        optionsBuilder.UseSqlServer(ConnectionString);
    }
}
```

> **注意** 定义连接字符串的另一种方法是使用依赖注入，这将在本章后面的“使用依赖注入”部分中介绍。

## 创建数据库

模型和上下文类已定义。现在也可以以编程方式创建数据库。首先，实例化 BooksContext 对象。using 语句确保在 using 作用域结束时关闭数据库连接。

当你使用 DbContext 的 Database 属性时，会返回一个 DatabaseFacade。你可以使用它来创建和删除数据库，并直接发送 SQL 语句。调用 EnsureCreatedAsync 方法可确保创建数据库。如果数据库已存在，此方法返回 false。如果数据库不存在，则根据上下文和模型的定义创建数据库，并返回 true（代码文件 Intro/Program.cs）：

```
private async Task CreateTheDatabaseAsync()
{
    using (var context = new BooksContext())
    {
        bool created = await context.Database.EnsureCreatedAsync();
        string creationInfo = created ? "created" : "exists";
        Console.WriteLine($"Database {creationInfo}");
    }
}
```

运行程序时，如果之前已创建数据库，则字符串 "database exists" 将写入控制台。如果之前未创建数据库，则会创建数据库，随后输出字符串 "database created"。

> **注意** 许多代码示例使用 EF Core 的异步方法，例如 EnsureCreatedAsync 和 SaveChangesAsync。如果你不需要异步功能——例如，在控制台应用程序或可能的 Web 应用程序中——可以使用这些方法的同步变体。虽然异步有一些开销，但这些 API 的同步版本会阻塞调用线程。EnsureCreated 和 SaveChanges 是同步 API，有关异步方法的更多信息，请参阅第 15 章“异步编程”和第 21 章“任务与并行编程”。

> **注意** 使用上下文方法的 Async 变体允许在后台启动操作。但是，你不能在同一上下文上并行启动多个操作。你需要等待一个操作完成后才能启动下一个操作。

## 删除数据库

以编程方式删除数据库与创建数据库非常相似。你只需调用 DatabaseFacade 的 EnsureDeletedAsync 方法：

```
private async Task DeleteDatabaseAsync()
{
    Console.Write("Delete the database? ");
    string input = Console.ReadLine();
    if (input.ToLower() == "y")
    {
        using (var context = new BooksContext())
        {
            bool deleted = await context.Database.EnsureDeletedAsync();
            string deletionInfo = deleted ? "deleted" : "not deleted";
            Console.WriteLine($"database {deletionInfo}");
        }
    }
}
```

只需确保不要删除不应删除的数据库。请注意你使用的连接字符串。

## 写入数据库

创建数据库和 Books 表后，你可以向表中填充数据。调用 AddBookAsync 方法将 Book 对象添加到数据库。AddBookAsync 只是将 Book 对象添加到上下文，它不会将其写入数据库。调用 SaveChangesAsync 方法时会将对象写入（代码文件 Intro/Program.cs）：

```
private async Task AddBookAsync(string title, string publisher)
{
    using (var context = new BooksContext())
    {
        var book = new Book
        {
            Title = title,
            Publisher = publisher
        };
        await context.Books.AddAsync(book);
        int records = await context.SaveChangesAsync();
        Console.WriteLine($"{records} record added");
    }
    Console.WriteLine();
}
```

要添加一系列书籍，可以使用 AddRange 方法：

```
private async Task AddBooksAsync()
{
    using (var context = new BooksContext())
    {
        var b1 = new Book
        {
            Title = "Professional C# 6 and .NET Core 1.0",
            Publisher = "Wrox Press"
        };
        var b2 = new Book
        {
            Title = "Professional C# 5 and .NET 4.5.1",
            Publisher = "Wrox Press"
        };
        var b3 = new Book
        {
            Title = "JavaScript for Kids",
            Publisher = "Wrox Press"
        };
        var b4 = new Book
        {
            Title = "Web Design with HTML and CSS",
            Publisher = "For Dummies"
        };
        await context.AddRangeAsync(b1, b2, b3, b4);
        int records = await context.SaveChangesAsync();
        Console.WriteLine($"[{records} records added]");
        Console.WriteLine();
    }
}
```

运行应用程序并调用这些方法时，你可以使用 SQL Server 对象资源管理器查看写入数据库的数据。

## 从数据库读取

要从 C# 代码读取数据，只需调用 BooksContext 并访问 Books 属性。访问此属性会创建一个 SQL 语句以从数据库检索所有书籍（代码文件 Intro/Program.cs）：

```
private async Task ReadBooksAsync()
{
    using (var context = new BooksContext())
    {
        List<Book> books = await context.Books.ToListAsync();
        foreach (var b in books)
        {
            Console.WriteLine($"{b.Title} {b.Publisher}");
        }
    }
    Console.WriteLine();
}
```

调试期间打开 IntelliTrace 事件窗口时，你可以看到发送到数据库的 SQL 语句（这需要 Visual Studio Enterprise 版）：

```
SELECT [b].[BookId], [b].[Publisher], [b].[Title]
FROM [Books] AS [b]
```

Entity Framework 提供一个 LINQ 提供程序。使用它，你可以创建 LINQ 查询来访问数据库。你可以使用如下所示的方法语法：

```
private async Task QueryBooksAsync()
{
    using (var context = new BooksContext())
```

