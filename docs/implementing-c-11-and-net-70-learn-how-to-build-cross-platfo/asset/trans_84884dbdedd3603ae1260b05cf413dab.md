
[StringLength(20)]
public string FirstName { get; set; }
[StringLength(20)]
public string LastName { get; set; }
public DateTime DateOfBirth { get; set; }

[NotMapped]
public string FullName => FirstName + " " + LastName;
}

我们将修改 Employee 记录，使其从此基础记录继承：

```
namespace MvcDataApp.Models;
```

```
public record Employee : Person
{
    public DateTime StartDate { get; set; }
    public int JobId { get; set; }

    public Job Job { get; set; }
    public ICollection<Shift> Shifts { get; set; }
}
```

然后，我们将添加一个 Supervisor.cs 文件，其中将包含一个从 Employee 记录继承的记录：

```
namespace MvcDataApp.Models;
```

```
public record Supervisor : Employee
{
    public int TeamSize { get; set; }
}
```

不同映射类型的工作方式如下。如果我们使用 TPH，数据库中将只有一个表，因为我们只有一个继承层次结构（Person 到 Employee 到 Supervisor）。如果我们使用 TPT，将有三个表，一个用于 Person，一个用于 Employee，一个用于 Supervisor。每个表将只包含与原始实体类属性对应的字段，Id 列除外，该列将出现在所有表中。表将使用此列相互链接。如果我们使用新添加的 TPC 映射，将有两个表：Supervisors 和 Employees。Person 实体将没有关联的表，因为它是一个抽象记录。但是，每个表将包含整个继承层次结构中存在的所有字段。

为了演示 TPC 的工作原理，我们将删除现有数据库并修改 FactoryManagerContext 定义：

```
using Microsoft.EntityFrameworkCore;
using MvcDataApp.Models;

namespace MvcDataApp.Data;

public class FactoryManagerContext : DbContext
{

    public FactoryManagerContext(DbContextOptions<FactoryManagerContext>
    options) : base(options)
    {
    }

    public DbSet<Employee> Employees { get; set; }
    public DbSet<Supervisor> Supervisors { get; set; }
    public DbSet<Factory> Factories { get; set; }
    public DbSet<Job> Jobs { get; set; }
    public DbSet<Shift> Shifts { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Person>().UseTpcMappingStrategy();
        modelBuilder.Entity<Employee>();
        modelBuilder.Entity<Supervisor>();
        modelBuilder.Entity<Factory>();
        modelBuilder.Entity<Job>();
        modelBuilder.Entity<Shift>();
    }
}
```

要应用 TPC，我们需要在 OnModelCreating 方法的重写中注册所有实体对象，包括抽象类。我们还需要在注册层次结构基础类型（在本例中为 Person）的行上调用 UseTpcMappingStrategy。TPT 默认启用，也可以通过调用 UseTptMappingStrategy 方法显式启用。TPH 通过调用 UseTphMappingStrategy 方法启用。

现在，在删除原始数据库后，我们可以在创建新数据库时应用 TPC。为此，我们将用以下内容替换 DbInitializer 类中插入 Employee 记录的脚本：

```
var employees = new Employee[]
{
    new Employee
    {
        Id = 1,
        FirstName="Alexander",
        LastName="Marshall",
        DateOfBirth=DateTime.Parse("1982-09-12"),
        StartDate=DateTime.Parse("2017-09-01"),
        JobId = 2,
    },
    new Employee
    {
        Id=3,
        FirstName="Michael",
        LastName="Davidson",
        DateOfBirth=DateTime.Parse("1989-05-11"),
        StartDate=DateTime.Parse("2010-09-01"),
        JobId = 2,
    },
};
foreach (var e in employees)
{
    context.Employees.Add(e);
}
context.SaveChanges();
```

然后，我们将添加以下脚本来插入 Supervisor 记录：

```
var supervisors = new Supervisor[]
{
    new Supervisor
    {
        Id=1,
        FirstName="John",
        LastName="Smith",
        DateOfBirth=DateTime.Parse("1992-10-01"),
        StartDate=DateTime.Parse("2020-09-01"),
        JobId = 1,
    },
};
foreach (var s in supervisors)
{
    context.Employees.Add(s);
}
context.SaveChanges();
```

现在，我们的 Employees 表应该如图 5.9 所示：

| Id | FirstName | LastName | DateOfBirth | StartDate | JobId |
|---|---|---|---|---|---|
| 2 | Alexander | Marshall | 12/09/198... | 01/09/201... | 2 |
| 3 | Michael | Davidson | 11/05/1989... | 01/09/201... | 2 |

图 5.9：Employees 表中的数据

我们的 Supervisors 表应该如图 5.10 所示：

| Id | FirstName | LastName | DateOfBirth | StartDate | JobId | TeamSize |
|---|---|---|---|---|---|---|
| 1 | John | Smith | 01/10/199... | 01/09/202... | 1 | 0 |

图 5.10：Supervisors 表中的数据

现在，我们将继续介绍 EF7 的最后一个值得注意的新功能：拦截器。

## 拦截器

EF7 使用拦截器在发起查询时应用一些额外逻辑。此类拦截器需要实现 Microsoft.EntityFrameworkCore.Diagnostics 命名空间中的 IMaterializationInterceptor 接口。我们将添加一个示例。

让我们在原始项目的 Data 文件夹中创建 EmployeeCachingInterceptor.cs 文件，并用以下内容填充它：

```
using Microsoft.EntityFrameworkCore.Diagnostics;
using MvcDataApp.Models;
using System.Collections.Concurrent;

namespace MvcDataApp.Data;

public class EmployeeCachingInterceptor : IMaterializationInterceptor
{
    private static readonly ConcurrentDictionary<string, Employee>
    EmployeeCache = new();

    public InterceptionResult<object> CreatingInstance(
        MaterializationInterceptionData materializationData,
        InterceptionResult<object> result)
    {
        if (materializationData.EntityType.ClrType == typeof(Employee))
        {
            var employeeName = materializationData
            .GetPropertyValue<string>(nameof(Employee.FullName));
            if (EmployeeCache.TryGetValue(employeeName, out var
            employee))
            {
                Console.WriteLine($"Got employee '{
                employee.FullName}' from the cache.");
                return InterceptionResult<object>
                .SuppressWithResult(employee);
            }
        }

        return result;
    }
}
```

此拦截器使用并发字典来缓存 Employee 数据。如果特定的 Employee 记录存在于字典中，我们将检索它。否则，我们将从数据库中检索它。

现在，我们需要注册拦截器。为此，我们将向 FactoryManagerContext 类添加以下 `OnConfiguring` 方法的重写：

```
protected override void OnConfiguring(DbContextOptionsBuilder
optionsBuilder)
=> optionsBuilder.AddInterceptors(new
EmployeeCachingInterceptor());
```

这就结束了对 EF7 及其所有新功能的概述。

## 结论

在本章中，我们概述了关系数据库。我们还了解了 SQL——关系数据库用于与数据交互的语言。我们还介绍了 EF7 可以使用的各种方式。您现在应该熟悉设置关系数据库并将 EF7 连接到它的所有方式，无论是代码优先还是数据库优先。

代码优先方法允许您从代码创建全新的数据库。这种方法允许开发人员专注于代码，并允许框架自动化数据存储的创建。

数据库优先更适合 ORM 需要连接到现有数据库的场景。EF7 具有可以读取数据库架构并生成相应代码抽象的工具。

我们还介绍了 EF7 的最新功能，例如受保护的键，它们隐藏了键生成逻辑的实现细节，并防止开发人员意外将错误的键传递给方法。

在即将到来的章节中，您将学习如何使用 ASP.NET Core，它是构建 .NET 上 Web 应用程序的主要框架。

## 要点

- 关系数据库由通过所谓的外键关系相互链接的表定义。
- 结构化查询语言 (SQL) 的目的是与关系数据库交互。
- EF7 是主要（也是当前）的 .NET ORM，并具有使其与所有主要关系数据库类型兼容的库。
- EF7 既能从代码生成数据库，也能从现有数据库生成代码。
