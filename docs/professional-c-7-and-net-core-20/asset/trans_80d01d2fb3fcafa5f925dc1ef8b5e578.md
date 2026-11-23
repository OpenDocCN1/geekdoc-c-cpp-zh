

```csharp
var book = modelBuilder.Entity<Book>();
book.HasKey(p => p.BookId);
book.Property(p => p.Title).HasMaxLength(120).IsRequired();
book.Property(p => p.Publisher).HasMaxLength(50);
book.Property(p => p.TimeStamp)
    .HasColumnType("timestamp")
    .ValueGeneratedOnAddOrUpdate()
    .IsConcurrencyToken();
}
```

**注意** 除了将 IsConcurrencyToken 方法与 Fluent API 一起使用外，还可以将 ConcurrencyCheck 特性应用于需要检查并发的属性。

冲突处理检查的过程与之前所做的类似。用户 1 和用户 2 都会调用 PrepareUpdateAsync 方法，更改图书标题，并调用 UpdateAsync 方法在数据库中进行更改（代码文件 ConflictHandlingSample/Program.cs）：

```csharp
public static void ConflictHandling()
{
    // user 1
    var tuple1 = PrepareUpdate();
    tuple1.Book.Title = "user 1 wins";

    // user 2
    var tuple2 = await PrepareUpdate();
    tuple2.Book.Title = "user 2 wins";

    // user 1
    Update(tuple1.context, tuple1.book);
    // user 2
    Update(tuple2.context, tuple2.book);
    tuple1.context.Dispose();
    tuple2.context.Dispose();
    CheckUpdate(tuple1.book.BookId);
}
```

此处不再重复 PrepareUpdate 方法，因为该方法的实现方式与之前的示例相同。Update 方法有很大不同。为了查看更新前后的不同时间戳，为字节数组实现了一个名为 StringOutput 的自定义扩展方法，以可读形式将字节数组写入控制台。接下来，通过调用 ShowChanges 辅助方法显示 Book 对象的更改。调用 SaveChanges 方法将所有更新写入数据库。如果更新因 DbUpdateConcurrencyException 而失败，则会将失败信息写入控制台（代码文件 ConflictHandlingSample/Program.cs）：

```csharp
private static void Update(BookContext context, Book book, string user)
{
    try
    {
        Console.WriteLine($"{user}: updating id {book.BookId}, " +
            $"{book.TimeStamp.StringOutput()}");
        ShowChanges(book.BookId, context.Entry(book));
        context.SaveChanges();
        Console.WriteLine($"{user}: saved book {book.Title}");
        Console.WriteLine($"{user}: updated book {book.TimeStamp.StringOutput()}");
        Console.WriteLine($"{user}: {records} record(s) updated while updating " +
            $"{book.Title}");
    }
    catch (DbUpdateConcurrencyException ex)
    {
        Console.WriteLine($"{user}: update failed with {book.Title}");
        Console.WriteLine($"{ex.Message}");
        foreach (var entry in ex.Entries)
        {
            if (entry.Entity is Book b)
            {
                Console.WriteLine($"{b.Title} {b.TimeStamp.StringOutput()}");
                ShowChanges(book.BookId, context.Entry(book));
            }
        }
    }
}
```

对于与上下文关联的对象，可以使用 PropertyEntry 对象访问原始值和当前值。从数据库读取对象时检索到的原始值可通过 OriginalValue 属性访问，当前值可通过 CurrentValue 属性访问。PropertyEntry 对象可通过 EntityEntry 的 Property 方法访问，如 ShowChanges 和 ShowChange 方法所示（代码文件 ConflictHandlingSample/Program.cs）：

```csharp
private static void ShowChanges(int id, EntityEntry entry)
{
    void ShowChange(PropertyEntry propertyEntry) =>
        Console.WriteLine($"{id}: {propertyEntry.CurrentValue}, " +
        $"{propertyEntry.OriginalValue}, " +
        $"{propertyEntry.IsModified}");
    ShowChange(entry.Property("Title"));
    ShowChange(entry.Property("Publisher"));
}
```

为了将从 SQL Server 更新的 TimeStamp 属性的字节数组转换为可视输出，定义了扩展方法 StringOutput（代码文件 ConflictHandlingSample/ByteArrayExtensions.cs）：

```csharp
static class ByteArrayExtension
{
    public static string StringOutput(this byte[] data)
    {
        var sb = new StringBuilder();
        foreach (byte b in data)
        {
            sb.Append($"{b}: ");
        }
        return sb.ToString();
    }
}
```

运行应用程序时，您可以看到类似下面的输出。时间戳值和图书 ID 在每次运行时都不同。第一个用户将原始标题为 sample book 的图书更新为新标题 user 1 wins。IsModified 属性对 Title 属性返回 true，对 Publisher 属性返回 false，因为只有标题发生了更改。原始时间戳以 1.1.209 结尾，更新数据库后，时间戳更改为 117.114。与此同时，用户 2 打开了同一条记录，该图书的时间戳仍为 1.1.209。用户 2 更新此图书，但更新失败，因为该图书的时间戳与数据库中的时间戳不匹配。此时会抛出 DbUpdateConcurrencyException 异常。在异常处理程序中，异常原因会写入控制台，如程序输出所示：

```
user 1: updating id 1, timestamp 0.0.0.0.0.0.7.209.
id: 1, current: user 1 wins, original: sample book, modified: True
id: 1, current: Wrox Press, original: Wrox Press, modified: False
user 1: updated 0.0.0.0.0.0.7.210
user 1: 1 record(s) updated while updating user 1 wins
user 2: updating id: 1, timestamp 0.0.0.0.0.0.0.7.209.
id: 1, current: Sample 2 wins, original: Sample book, modified: False
id: 1, current: Sample original, original: Sample book, modified: False
user 2 update failed with user 2 wins
user 2 error: Database operation expected to affect 1 row(s) but actually
affected 0 row(s). Data may have been modified or deleted since entities were loaded.
See http://go.microsoft.com/fwlink/?LinkId=527962 for information on
understanding and handling optimistic concurrency exceptions.
user 2 wins 0.0.0.0.0.0.7.209
id: 1, current: user 2 wins, original: Sample book, modified: True
id: 1, current: Sample, original: Sample, modified: False
this is the updated state: user 1 wins
```

使用并发标记并处理 DbConcurrencyException 时，您可以根据需要处理并发冲突。例如，可以自动解决并发问题。如果更改了不同的属性，可以检索更改的记录并合并更改。如果更改的属性是用于某些计算的数字（例如点系统），可以递增或递减两次更新中的值，仅在达到限制时抛出异常。您还可以要求用户解决并发问题，方法是向用户提供数据库中当前的信息，并询问他想要或她想要进行哪些更改，但不要向用户提出过多要求。用户可能只想摆脱这个很少显示的对话框，这意味着他或她可能在不阅读对话框的情况下单击“确定”或“取消”并导致冲突，您还可以编写日志并通知系统管理员需要解决一个问题。

## 上下文池

使用 EF Core 2.0，可以通过池化上下文来提高性能。连接已经池化很长时间了。您应该在需要连接之前立即打开连接，并在使用后立即关闭。使用 EF Core 时，此行为已在框架中实现。关闭连接时，与数据库服务器的连接并未真正关闭。相反，连接会返回到池中，并在下次打开连接时重复使用。连接池通过连接字符串进行配置。

DB 上下文的使用准则与连接类似。应在需要上下文之前立即创建它，并在使用后立即关闭（释放）它。此操作的开销没有您想象的那么显著。模型不会在每次新调用上下文时重新初始化，而是会重复使用模型。与使用 XML 文件映射的 Entity Framework 相比，创建上下文的开销现在比使用 EF Core 时要大得多。但是，当您拥有大型上下文时，创建上下文的开销在您的场景中可能仍然很大。在此，您可以通过使用上下文池来提高性能。

要使用上下文池，必须使用依赖注入。要激活上下文池，您只需将 EF Core 注册从 AddDbContext 更改为 AddDbContextPool。这样，注入的上下文（示例代码中的 BooksContext）将从上下文池中获取。

```csharp
var services = new ServiceCollection();
services.AddTransient<BooksController>();
services.AddTransient<BooksServices>();
services.AddIdentityFrameworkSqlServer();
services.AddDbContextPool<BooksContext>(options =>
    options.UseSqlServer("connectionstring"));
services.AddLogging();
Container = services.BuildServiceProvider();
```

