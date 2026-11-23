

![](img/f39ef1cbdb002552be11a83e02969baf_871_0.png)

图 26-3

User 类型的定义类似。除了拥有 Name 属性之外，User 类型还定义了与 Book 类型的三种不同关系（代码文件 RelationUsingFluentAPI/User.cs）：

```csharp
public class User
{
    public int UserId { get; set; }
    public string Name { get; set; }
    public List<Book> WrittenBooks { get; set; }
    public List<Book> ReviewedBooks { get; set; }
    public List<Book> EditedBooks { get; set; }
    public List<Book> VettedBooks { get; set; }
}
```

Chapter 类与 Book 类存在关联。不过，Chapter 类不同于 Book 类，因为 Chapter 类还定义了一个用于关联外键的属性：BookId（代码文件 RelationUsingFluentAPI/Chapter.cs）：

```csharp
public class Chapter
{
    public int ChapterId { get; set; }
    public int Number { get; set; }
    public string Title { get; set; }
    public Book Book { get; set; }
    public int BookId { get; set; }
}
```

模型类型之间的映射现在在 BooksContext 的 OnModelCreating 方法中定义。Book 类与多个 Chapter 对象关联；这是通过 HasMany 和 WithOne 定义的。Chapter 类与一个 Book 对象关联；这是通过 HasOne 和 WithMany 定义的。由于 Chapter 类中也存在外键属性，因此使用 HasForeignKey 方法来指定该键（代码文件 RelationUsingFluentAPI/BooksContext.cs）：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Book>()
    .HasMany(b => b.Chapters)
    .WithOne(c => c.Book);
    modelBuilder.Entity<Book>()
    .HasOne(b => b.Author)
    .WithMany(a => a.WrittenBooks);
    modelBuilder.Entity<Book>()
    .HasOne(b => b.Reviewer)
    .WithMany(r => r.ReviewedBooks);
    modelBuilder.Entity<Book>()
    .HasOne(b => b.Editor)
    .WithMany(e => e.EditedBooks);
    modelBuilder.Entity<Chapter>()
    .HasOne(c => c.Book)
    .WithMany(b => b.Chapters);
    modelBuilder.Entity<Chapter>()
    .HasForeignKey(c => c.BookId);
    modelBuilder.Entity<User>()
    .HasMany(a => a.WrittenBooks)
    .WithOne(b => b.Author);
    modelBuilder.Entity<User>()
    .HasMany(r => r.ReviewedBooks)
    .WithOne(b => b.Reviewer);
    modelBuilder.Entity<User>()
    .HasMany(e => e.EditedBooks)
    .WithOne(b => b.Editor);
}
```

## 按约定实现的每层一个表（Table per Hierarchy with Conventions）

EF Core 也支持每层一个表（TPH）关系类型。使用这种关系时，多个形成层次结构的模型类用于映射到单个表。可以使用约定和 Fluent API 来指定这种关系。

让我们先使用约定，以及如图 26-4 所示形成层次结构的 Payment、CashPayment 和 CreditcardPayment 类型。Payment 是基类；CashPayment 和 CreditcardPayment 从它派生。

![](img/f39ef1cbdb002552be11a83e02969baf_872_0.png)

图 26-4

在此实现中，Payment 类使用 PaymentId 属性定义主键，以及必需的 Name 属性和 Amount 属性。Amount 属性映射到数据库列类型 Money（代码文件 TPHWithConventions/Payment.cs）：

```csharp
public class Payment
{
    public int PaymentId { get; set; }

    [Required]
    public string Name { get; set; }

    [Column(TypeName = "Money")]
    public decimal Amount { get; set; }
}
```

CreditcardPayment 类从 Payment 派生并添加了 CreditcardNumber 属性（代码文件 TPHWithConventions/CreditcardPayment.cs）：

```csharp
public class CreditcardPayment : Payment
{
    public string CreditcardNumber { get; set; }
}
```

最后，CashPayment 类从 Payment 派生但不声明任何额外成员（代码文件 TPHWithConventions/CashPayment.cs）：

```csharp
public class CashPayment : Payment
{
}
```

EF Core 上下文类 BankContext 为层次结构中的每个类定义 DbSet 属性（代码文件 TPHWithConventions/BankContext.cs）：

```csharp
public class BankContext : DbContext
{
    private const string ConnectionString = @"server=(localdb)\MSSQLLocalDb;" +
        "Database=LocalBank;Trusted_Connection=True";

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        base.OnConfiguring(optionsBuilder);
        optionsBuilder.UseSqlServer(ConnectionString);
    }

    public DbSet<Payment> Payments { get; set; }
    public DbSet<CreditcardPayment> CreditcardPayments { get; set; }
    public DbSet<CashPayment> CashPayments { get; set; }
}
```

创建的示例数据定义了两个 CashPayment 和一个 CreditcardPayment 付款（代码文件 TPHWithConventions/Program.cs）：

```csharp
private static void AddSampleData()
{
    using (var context = new BankContext())
    {
        context.Payments.Add(
            new CashPayment { Name = "Donald", Amount = 0.5M });
        context.Payments.Add(
            new CashPayment { Name = "Scrooge", Amount = 20000M });
        context.CreditcardPayments.Add(
            new CreditcardPayment
            {
                Name = "Gus Goose",
                Amount = 300M,
                CreditcardNumber = "987654321"
            });
        context.SaveChanges();
    }
}
```

运行应用程序创建数据库时，只会创建一个表——Payments（如图 26-5 所示）。该表定义了一个 Discriminator 列，用于将表中的记录映射到相应的模型类型。

![](img/f39ef1cbdb002552be11a83e02969baf_873_0.png)

图 26-5

要仅查询层次结构中的特定类型，可以使用 OfType 扩展方法。在以下代码片段中，可以看到仅返回 CreditcardPayment 类型付款的查询（代码文件 TPHWithConventions/Program.cs）：

```csharp
private static void QuerySample()
{
    using (var context = new BankContext())
    {
        var creditcardPayments = context.Payments.OfType<CreditcardPayment>();
        foreach (var payment in creditcardPayments)
        {
            Console.WriteLine($"{payment.Name}, {payment.Amount}");
        }
    }
}
```

使用 OfType，EF Core 会创建带有 WHERE 子句的查询，以区分仅具有 CreditcardPayment 值的记录：

```sql
SELECT [p].[PaymentId], [p].[Amount], [p].[Discriminator], [p].[Name],
    [p].[CreditcardNumber]
FROM [Payments] AS [p]
WHERE [p].[Discriminator] = N'CreditcardPayment'
```

当然，在此场景下，也可以调用上下文属性 CreditcardPayments，这会生成相同的查询。

## 使用 Fluent API 实现的每层一个表（Table per Hierarchy with Fluent API）

使用 Fluent API，您可以更好地控制层次结构的定义。在此方式下，Payment 类已移除特性，现在是一个抽象类型（代码文件 TPHWithFluentAPI/Payment.cs）：

```csharp
public abstract class Payment
{
    public int PaymentId { get; set; }
    public string Name { get; set; }
    public decimal Amount { get; set; }
}
```

CreditcardPayment 和 CashPayment 类与前面示例中的相同，因此此处不再重复。上下文有所不同。区分符的新名称是 Type。这应该只是 Payments 表中的一个列，但不应在 Payment 类型中显示。字符串 Cash 和 Creditcard 应该用于区分模型类型。对于所有字符串，都定义了 ColumnNames 和 ColumnValues 类（代码文件 TPHWithFluentAPI/BankContext.cs）：

```csharp
public static class ColumnNames
{
    public const string Type = nameof(Type);
}

public static class ColumnValues
{
    public const string Cash = nameof(Cash);
    public const string Creditcard = nameof(Creditcard);
}
```

此次上下文为所有不同的 Payment 类型仅定义了一个 Payments 属性。当然，也可以拥有专用属性，但在前面示例中这是必需的。Name 属性所需的架构信息以及 Amount 属性的 Money 类型现在在 OnModelCreating 方法中指定，而不是使用特性。TPH 层次结构通过 HasDiscriminator 方法指定。区分符的名称是 Type，它也被指定为一个

