

```csharp
{
    item.State = EntityState.Modified;
    item.CurrentValues[IsDeleted] = true;
}
}
return base.SaveChangesAsync(cancellationToken);
}
```

> 注意 示例代码中使用的变更跟踪器将在“对象跟踪”部分稍后详细介绍。

> 注意 如果有 IsDeleted 属性，在使用普通查询时，不返回 IsDeleted 设置为 true 的实体是个好主意。你可以使用 EF Core 2.0 的全局查询过滤器功能来实现这一点，该功能将在同名部分稍后讨论。

要显示已删除的实体，定义了 DeleteBookAsync 方法来删除传递给该方法的 ID 的实体。这里，通过传递实体对象调用 Remove 方法，并调用 SaveChanges（代码文件 BooksSample/Program.cs）：

```csharp
private async Task DeleteBookAsync(int id)
{
    using (var context = new BooksContext())
    {
        Book b = await context.Books.FindAsync(id);
        if (b == null) return;
        context.Books.Remove(b);
        int records = await context.SaveChangesAsync();
        Console.WriteLine($"{records} books deleted");
    }
    Console.WriteLine();
}
```

幕后，由于对 SaveChangesAsync 方法的更改，IsDeleted 影子属性被设置。要验证这一点，可以通过传递 IsDeleted 字符串使用 EF.Property 方法来访问影子属性。带有此标志的所有 Book 实体都在 QueryDeletedBooksAsync 方法中显示：

```csharp
private async Task QueryDeletedBooksAsync()
{
    using (var context = new BooksContext())
    {
        IQueryable<Book> deletedBooks =
        context.Books
        .Where(b => EF.Property<bool>(b, "IsDeleted"))
        .ToListAsync();
        foreach (var book in deletedBooks)
        {
            Console.WriteLine($"deleted: {book}");
        }
    }
}
```

> 注意 EF 是 Microsoft.EntityFrameworkCore 命名空间中的一个静态类，在 EF 类型不可用时提供有用的静态方法。在本节中，你已经看到了可用于访问影子状态的 Property 方法。本章稍后，EF 类将与编译查询和 EF.Functions 一起使用。

## 查询

既然我们已经定义了模型，让我们深入了解查询的更多细节。本节涵盖

- 基本查询
- 服务器和客户端上的求值
- 原始 SQL 查询
- 用于更好性能的编译查询
- 全局查询过滤器
- EF.Functions

### 基本查询

你已经看到，访问 DbSet 的上下文属性将返回指定表的所有实体列表。让我们更详细地看一下。

访问 Books 属性将从数据库返回所有图书记录（代码文件 BooksSample/QuerySamples.cs）：

```csharp
private async Task QueryAllBooksAsync()
{
    Console.WriteLine(nameof(QueryAllBooksAsync));
    using (var context = new BooksContext())
    {
        List<Book> books = await context.Books.ToListAsync();
        foreach (var b in books)
        {
            Console.WriteLine(b);
        }
    }
    Console.WriteLine();
}
```

使用异步 API，还可以使用 ToAsyncEnumerable 方法返回的 IAsyncEnumerable，并使用 ForEachAsync 方法代替 foreach 循环：

```csharp
await context.Books.ToAsyncEnumerable()
    .ForEachAsync(b =>
    {
        Console.WriteLine(b);
    });
```

访问 Books 属性会导致发送到数据库的以下 SQL 语句：

```sql
SELECT [b].[BookId], [b].[IsDeleted], [b].[LastUpdated], [b].[Publisher],
       [b].[Title]
FROM [Books] AS [b]
```

你可以使用 Find 和 FindAsync 方法查询具有特定键的对象。如果未找到记录，该方法返回 null：

```csharp
Book b = await context.Books.FindAsync(id);
if (b == null)
{
    // ...
}
```

这会导致带有 TOP (1) 和 WHERE 子句的 SELECT SQL 语句：

```sql
SELECT TOP(1) [e].[BookId], [e].[IsDeleted], [e].[LastUpdated],
[e].[Publisher], [e].[Title]
FROM [Books] AS [e]
WHERE [e].[BookId] = @__get_Item_0
```

除了使用 Find 方法，你还可以使用同步的 Single 或 SingleOrDefault 方法，或异步变体 SingleAsync 或 SingleOrDefaultAsync。Single 和 SingleOrDefault 的区别在于，当未找到记录时 Single 会引发异常，而 SingleOrDefault 在未找到记录时返回 null。如果找到多条记录，这些方法也会引发异常。

以下代码片段使用 SingleOrDefaultAsync 方法来查询图书标题：

```csharp
Book book = await context.Books.SingleOrDefaultAsync(b => b.Title == title);
```

生成的 SQL 语句请求 TOP(2) 条记录，这允许在找到两条记录时引发异常：

```sql
SELECT TOP(2) [b].[BookId], [b].[IsDeleted], [b].[LastUpdated],
[b].[Publisher], [b].[Title]
FROM [Books] AS [b]
WHERE [b].[Title] = @__title_0
```

Where 方法允许基于条件进行简单过滤。你也可以在 Where 表达式中使用 Contains 方法。Where 方法没有异步变体，因为 Where 方法使用延迟求值。你可以使用 foreach 语句遍历查询的所有结果。但是，foreach 会触发查询执行并阻塞线程，直到检索到结果。不要将 Where 方法的结果与 foreach 一起使用，你可以使用 ToListAsync 在任务中立即触发执行：

```csharp
List<Books> books = await context.Books
.Where(b => b.Title.Contains(title))
.ToListAsync();
```

生成的 SQL 语句在 SQL 子句中使用简单的 WHERE：

```sql
SELECT [b].[BookId], [b].[IsDeleted], [b].[LastUpdated], [b].[Publisher],
[b].[Title]
FROM [Books] AS [b]
WHERE (CHARINDEX(@__title_0, [b].[Title]) > 0) OR (@__title_0 = N'')
```

在第 12 章中，你可以阅读更多可与 EF Core 一起使用的 LINQ 方法和 LINQ 子句。只需记住，LINQ to Objects 与 LINQ to EF Core 之间的实现不同。使用 LINQ to EF Core 时，会使用表达式树，允许在运行时使用完整的 LINQ 表达式创建 SQL 查询。使用 LINQ to Objects 时，大多数 LINQ 查询都定义在 Enumerable 类中。使用表达式树的 LINQ 在 Queryable 类中实现，许多针对 EF Core 的增强功能（例如异步变体）都在 EntityFrameworkQueryableExtensions 类中实现。有关表达式树的更多信息，也请查看第 12 章。

## 客户端和服务器求值

查询的每一部分都不能转换为 SQL 语句并在服务器上运行。有些部分需要在客户端运行。EF Core 允许透明的客户端和服务器求值。如果无法解析查询，它会自动在客户端运行。这对于使用不同提供程序具有很大优势。例如，使用一个提供程序时，查询可以完全在服务器上求值。使用不转换所有查询的不同提供程序时，程序仍然可以运行，但某些部分现在在客户端上求值。

让我们看一个 n 对 n 关系的示例。Book 类型通过关系实体与 Author 类型相关联。一本书可以由多个作者撰写，一位作者可以撰写多本书。

以下代码片段通过 Books 属性访问 Book 对象。Where 方法用于过滤，OrderBy 方法定义顺序。使用 Select 方法定义结果——包括使用 BookAuthors 属性与作者的关系：

```csharp
var books = context.Books
    .Where(b => b.Title.StartsWith("Pro"))
    .OrderBy(b => b.Title)
    .Select(b => new
    {
        b.Title,
        Authors = b.BookAuthors
    });
```

所有这些都使用 EF Core 2.0 转换为 SQL 语句。求值完全在服务器上进行，使用 SELECT、INNER JOIN、WHERE 和 ORDER BY 将 Where、OrderBy 和 Select 与关系一起转换：

```sql
SELECT [b].[BookAuthors].[BookId], [b].[BookAuthors].[AuthorId]
FROM [BookAuthors] AS [b].[BookAuthors]
INNER JOIN
SELECT [b0].[Id], [BookId], [b0].[Title]
FROM [Books] AS [b0]
WHERE [b0].[Title] LIKE 'N'Pro' + 'N%' AND (LEFT([b0].[Title], LEN(N'Pro')) =
N'Pro') ON [b].[BookAuthors].[BookId] = [t].[BookId]
ORDER BY [t].[Title], [t].[BookId]
```

如果修改 SELECT 语句以返回包含作者的逗号分隔字符串，结果会非常不同。以下代码片段执行此操作：将字符串分配给 Authors 属性。使用 BookAuthors 关系，仅选择作者的 FirstName 和 LastName 属性，string.Join 将列表连接为单个字符串（代码文件 BookSample/QuerySamples.cs）：

```csharp
var books = context.Books
    .Where(b => b.Title.StartsWith("Pro"))
    .OrderBy(b => b.Title)
    .Select(b => new
    {
        b.Title,
        Authors = string.Join(", ", b.BookAuthors.Select(a =>
        $"{a.Author.FirstName} {a.Author.LastName}").ToArray())
    });
```

EF Core 2.0 无法将此查询转换为 SQL 语句。EF Core 的日志信息显示此警告：

```
warn: Microsoft.EntityFrameworkCore.Query[20500]
    The LINQ expression 'Join Author.Author in value(
    Microsoft.EntityFrameworkCore.Query.Internal.EntityQueryable`1[
    BooksSample.Book]) on property[a] (AuthorId) equals
    Property[a.Author], 'AuthorId''
    could not be translated and will be evaluated locally.
```

