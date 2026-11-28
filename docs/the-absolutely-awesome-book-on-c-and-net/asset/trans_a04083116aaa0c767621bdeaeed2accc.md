
如果你将最终的 LINQ 查询与开头提到的等效 SQL 查询进行比较，就会看到高度的相似性。最重要的区别在于，select 部分位于 LINQ 查询的末尾，而位于 SQL 查询的开头。其余只是细微的语法差异。

然而，当与 C# 和 .NET 框架一起使用时，LINQ 查询是强类型的，并且会在编译时针对被查询的类型进行验证。

如果示例中 Person 类的某个属性被重命名或移除，代码将无法再编译。只要保持类型与数据库结构同步（使用迁移进行代码优先建模，或使用脚手架进行数据库优先建模），查询中的任何错误都会在编译时被发现。

另一方面，包含 SQL 查询的字面字符串不会针对底层数据库结构进行验证。不匹配只能在运行时检测到。

## Q50. LINQ 查询语法如何转换为 C# 方法调用？

与普通 C# 代码相比，LINQ 查询语法与 SQL 查询更为相似。

尽管乍看之下可能并不明显，但它仍会编译为常规方法调用。它们都是作为 `IEnumerable<T>` 和 `IQueryable<T>` 接口的扩展方法实现的。

让我们看看各个查询部分是如何转换为相应方法调用的。

投影由 `Select` 方法实现。映射通过委托定义，通常实现为 lambda 函数：

```
var query = persons.Select(person => new { person.FirstName, person.LastName });
```

上述调用等效于以下查询语法：

```
var query =
from person in persons
select new { person.FirstName, person.LastName };
```

每个扩展方法都返回类型为 IEnumerable<T> 的值，这使得可以链式调用多个方法。可以通过调用 `Where` 方法来添加筛选：

```
var query = persons
    .Where(person => person.Age > 21)
    .Select(person => new { person.FirstName, person.LastName });
```

可以使用 OrderBy 和 OrderByDescending 方法定义排序顺序：

```
var query = persons
    .Where(person => person.Age > 21)
    .OrderByDescending(person => person.Age)
    .Select(person => new { person.FirstName, person.LastName });
```

到目前为止的所有示例中，方法调用的顺序与查询语法中等效代码相应部分的顺序一致：

```
var query =
    from person in persons
    where person.Age > 21
    orderby person.Age descending
    select new { person.FirstName, person.LastName };
```

与查询语法不同，方法语法并不严格要求 Select 方法是查询中的最后一个。即使把它放在其他位置，代码仍然可以工作：

```
var query = persons
    .Select(person => new { person.FirstName, person.LastName,
        person.Age })
    .OrderByDescending(person => person.Age)
    .Where(person => person.Age > 21);
```

然而，不同的顺序会影响语义，因为方法会按照列出的顺序执行。在最近的示例中，我在 Select 方法返回的匿名类型中包含了 Age 属性。这是必需的，因为放在 Select 方法之后的方法会使用 Age 属性。

如果我将 Age 属性从匿名类型中排除，代码将无法再编译，因为后续的方法调用无法访问该属性：

```
var query = persons
.Select(person => new { person.FirstName, person.LastName })
.OrderByDescending(person => person.Age) // won't compile
.Where(person => person.Age > 21);
```

此外，当使用方法调用时，如果要返回未更改的源类型，当然完全不需要 Select 方法。在查询语法中，这样的查询仍然必须包含 select 部分：

```
var query =
from person in persons
where person.Age > 21
select person;
```

直接转换为方法调用将得到以下代码：

```
var query = persons
.Where(person => person.Age > 21)
.Select(person => person);
```

但由于这个 Select 调用只是原样返回每个项，因此可以省略它而不影响结果：

```
var query = persons.Where(person => person.Age > 21);
```

每种 LINQ 语法都有其优点和缺点：

- 查询语法更短，通常也更容易理解。

- 方法语法是标准 C# 代码。这使得更容易看出将执行哪些操作。

然而，并非所有 LINQ API 都可以通过查询语法使用。许多方法必须直接调用，因为它们在查询语法中没有等效项。

例如，可以调用 Take 方法来限制查询返回的最大项数：

```
var query = persons
    .Where(person => person.Age > 21)
    .OrderByDescending(person => person.Age)
    .Take(1)
    .Select(person => new { person.FirstName, person.LastName });
```

Skip 方法通常与 Take 方法结合使用。它会导致跳过序列开头指定数量的项。与 Take 方法一起，它可以用于实现分页：

```
var query = persons
    .Where(person => person.Age > 21)
    .OrderByDescending(person => person.Age)
    .Skip(10)
    .Take(10)
    .Select(person => new { person.FirstName, person.LastName });
```

每页 10 项时，上述示例将返回第二页的结果（它会跳过前 10 项并返回接下来的 10 项）。

尽管查询语法中没有等效的关键字可用，但可以将查询语法与方法调用结合使用：

```
var query = (
    from person in persons
    where person.Age > 21
    orderby person.Age descending
    select new { person.FirstName, person.LastName }
).Skip(10).Take(10);
```

还有其他常用的 LINQ 操作仅作为扩展方法提供。

- 当集合中至少有一项与给定谓词匹配时，Any 方法返回 true：

```
var any = persons.Any(person => person.Age > 21);
```

当不使用谓词时，如果集合包含任何项，即如果它非空，Any 方法将返回 true：

```
var notEmpty = persons.Any();
```

- 相比之下，只有当集合中的每一项都与给定谓词匹配时，All 方法才返回 true：

```
var all = persons.All(person => person.Age > 21);
```

- 处理嵌套集合时，可以使用 SelectMany 方法将多个内部集合的结果扁平化为单个集合。如果不使用它，就必须使用两个嵌套循环来遍历内部集合中的所有项：

```
var guests = rooms.Select(room => room.Guests);

foreach (var roomGuests in guests)
{
    foreach (var guest in roomGuests)
    {
        // process guest
    }
}
```

通过使用 SelectMany 方法而不是 Select 方法，只需一个循环就足以实现相同效果：

```
var guests = rooms.SelectMany(room => room.Guests);

foreach (var guest in guests)
{
    // process guest
}
```

当我们不关心各个父项时，这会简化代码。它还允许我们在扁平化后的集合上使用进一步的 LINQ 方法：

```
var guestsOfAge = rooms
    .SelectMany(room => room.Guests)
    .Where(guest => guest.Age > 21);
```

## 第六部分 - 语言集成查询（LINQ）

当需要此类仅使用方法形式的 LINQ 操作时，每个人都可以自行决定是仍然部分使用查询语法，还是使用方法语法编写整个查询。

## Q51. 如何使用 LINQ 表示内连接和外连接？

内连接和外连接这两个术语源自关系数据库。它们都用于将来自两个独立数据源的数据合并为单个结果。

内连接仅包括第一个数据源中在第二个数据源中有匹配项的那些项。每有一个匹配项，就会包含一次。

| 编号 | 名 | 姓 |
|---|---|---|
| 1 | John | Doe |
| 2 | Jane | Roe |
| 3 | Max | Lane |

| 学生编号 | 课程编号 | 注册日期 |
|---|---|---|
| 1 | 101 | 2018-02-15 |
| 1 | 102 | 2018-02-15 |
| 2 | 102 | 2018-02-17 |

| 编号 | 名 | 姓 | 课程编号 | 注册日期 |
|---|---|---|---|---|
| 1 | John | Doe | 101 | 2018-02-15 |
| 1 | John | Doe | 102 | 2018-02-15 |
| 2 | Jane | Roe | 102 | 2018-02-17 |

图 1：内连接

要创建一个带内连接的 LINQ 查询，我们将从以下两个集合开始：
