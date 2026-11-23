

## 对象查询

可以使用 ObjectQuery<T> 类或其派生类 ObjectSet<T> 定义查询。以下示例（代码文件 FormulaDemo/Program.cs）演示了访问所有 Racer 实体的简单查询。生成的 FormulaEntities 类的 Racers 属性返回一个 ObjectSet<Racer>：

```
using (FormulaEntities data = new FormulaEntities())
{
    ObjectSet<Racer> racers = data.Racers;
    Console.WriteLine(racers.CommandText);
    Console.WriteLine(racers.ToTraceString());
}
```

CommandText 属性返回的 Entity SQL 语句如下所示：

```
[FormulaEntities].[Racers]
```

这就是你之前与 EntityCommand 对象一起使用的语句。那么发送到数据库的 T-SQL 语句呢？ToTraceString 方法会显示它：

```
SELECT
[Extent1].[Id] AS [Id],
[Extent1].[FirstName] AS [FirstName],
[Extent1].[LastName] AS [LastName],
[Extent1].[Nationality] AS [Nationality],
[Extent1].[Starts] AS [Starts],
[Extent1].[Wins] AS [Wins],
[Extent1].[Points] AS [Points],
[Extent1].[DateOfBirth] AS [DateOfBirth],
[Extent1].[DateOfDeath] AS [DateOfDeath]
FROM [dbo].[Racers] AS [Extent1]
```

除了从对象上下文访问 Racers 属性外，还可以使用 CreateQuery 方法创建查询：

```
ObjectQuery<Racer> racers =
data.CreateQuery<Racer>("[FormulaEntities].[Racers]");
```

这与使用 Racers 属性类似。

现在，根据条件筛选车手会很有趣。可以使用 ObjectQuery<T> 类的 Where 方法来实现。Where 是创建 Entity SQL 的查询生成器方法之一。此方法需要一个字符串形式的谓词，以及可选的 ObjectParameter 类型参数。以下示例中显示的谓词指定只应返回来自巴西的车手。关键字 it 指定集合中的项；Country 是 Country 列。ObjectParameter 构造函数的第一个参数引用谓词的 Country 参数，但不列出 @ 符号：

```
string country = "Brazil";
ObjectQuery<Racer> racers = data.Racers.Where("it.Country = @Country",
    new ObjectParameter("Country", country));
```

通过访问查询的 CommandText 属性，可以立即看到其背后的原理。使用 Entity SQL 时，SELECT VALUE it 将 it 声明为访问列的变量：

```
SELECT VALUE it
FROM
[FormulaEntities].[Racers]
AS
it
WHERE
it.Nationality = @Country
```

ToTraceString 方法显示生成的 SQL 语句：

```
SELECT
[Extent1].[Id] AS [Id],
[Extent1].[FirstName] AS [FirstName],
[Extent1].[LastName] AS [LastName],
[Extent1].[Nationality] AS [Nationality],
[Extent1].[Starts] AS [Starts],
[Extent1].[Wins] AS [Wins],
[Extent1].[Points] AS [Points],
[Extent1].[DateOfBirth] AS [DateOfBirth],
[Extent1].[DateOfDeath] AS [DateOfDeath],
[Extent1].[DateOfBirth] AS [DateOfBirth],
[Extent1].[DateOfDeath] AS [DateOfDeath]
FROM [dbo].[Racers] AS [Extent1]
WHERE [Extent1].[Nationality] = @Country
```

当然，也可以指定完整的 Entity SQL：

```
string country = "Brazil";
ObjectQuery<Racer> racers =
    context.CreateQuery<Racer>(
    "SELECT VALUE it FROM FormulaEntities.Racers AS it " +
    "WHERE it.Nationality = @Country",
    new ObjectParameter("Country", country));
```

ObjectQuery<T> 类提供了多个查询生成器方法，如下表所示。其中许多方法与第 11 章“语言集成查询”中介绍的 LINQ 扩展方法非常相似。这里的方法与 LINQ 扩展方法的一个重要区别在于，ObjectQuery<T> 的参数类型通常是字符串，而不是委托或 expression<T> 类型的参数。

| OBJECTQUERY<T> 查询生成器方法 | 说明 |
|---|---|
| Where | 根据条件筛选结果。 |
| Distinct | 创建具有唯一结果的查询。 |
| Except | 返回不满足除外筛选器条件的项的结果。 |
| GroupBy | 创建新查询以根据指定标准对实体进行分组。 |
| Include | 如前所述，在处理关系时，相关项是延迟加载的。需要调用 EntityCollection<T> 类的 Load 方法才能将相关实体加载到对象上下文中。不使用 Load 方法，可以使用 Include 方法指定查询以立即获取相关实体。 |
| OfType | 指定仅返回特定类型的实体。这在 TPH 关系中非常有用。 |
| OrderBy | 定义实体的排序顺序。 |
| Select | 这些方法返回结果的投影。Select 以 DbDataRecord 形式返回结果项。SelectValue 返回由泛型参数 TResultType 定义的标量值或复杂类型值。 |
| SelectValue | |
| Skip | 这些方法对分页很有用。使用 Skip 方法跳过指定数量的项，并使用 Top 方法获取指定数量的项。 |
| Top | |
| Intersect | 这些方法用于合并两个查询。Intersect 返回仅包含两个查询中都有的结果的查询。 |
| Union | Union 合并查询并返回不重复的完整结果。UnionAll 还包括重复项。 |
| UnionAll | |

以下示例（代码文件 QueryDemo/Program.cs）演示了如何使用这些查询生成器方法。这里，使用 Where 方法筛选车手，仅返回来自美国的车手；OrderBy 方法指定降序排序，首先按获胜次数排序，然后按出赛次数排序。最后，使用 Top 方法，结果中仅返回前三名车手：

```
using (var data = new Formula1Entities())
{
    string country = "USA";
    ObjectQuery<Racer> racers = data.Racers.Where("it.Nationality = @Country",
        new ObjectParameter("Country", country))
        .OrderBy("it.Wins DESC, it.Starts DESC")
        .Top("3");
    foreach (var racer in racers)
    {
        Console.WriteLine("{0} {1}, wins: {2}, starts: {3}",
            racer.FirstName, racer.LastName, racer.Wins, racer.Starts);
    }
}
```

前面查询的结果如下：

Mario Andretti, wins: 12, starts: 128
Dan Gurney, wins: 4, starts: 87
Phil Hill, wins: 3, starts: 48

## LINQ to Entities

在本书的几个章节中，你已经了解了用于查询对象、数据库和 XML 的 LINQ。当然，LINQ 也可用于查询实体。使用 LINQ to Entities 时，LINQ 查询的源是 ObjectQuery<T>。因为 ObjectQuery<T> 实现了 IQueryable 接口，所以为查询选择的扩展方法是由 System.Linq 命名空间中的 Queryable 类定义的。使用此类定义的扩展方法带有 Expression<T> 参数；这就是编译器将表达式树写入程序集的原因。有关表达式树的更多信息，请参阅第 11 章。然后，表达式树会从 ObjectQuery<T> 类解析为 SQL 查询。

如以下示例（代码文件 QueryDemo/Program.cs）所示，可以使用简单的 LINQ 查询返回获胜次数超过 40 次的车手：

```
using (var data = new Formula1Entities())
{
    var racers = from r in data.Racers
                 where r.Wins > 40
                 orderby r.Wins descending
                 select r;
    foreach (Racer r in racers)
    {
        Console.WriteLine("{0} {1}", r.FirstName, r.LastName);
    }
}
```

访问 Formula1 数据库的结果如下：

Michael Schumacher
Alain Prost
Ayrton Senna

还可以定义 LINQ 查询来访问关系，如下一个示例所示。变量 r 引用车手，变量 rr 引用所有比赛结果。使用 where 子句定义筛选条件，仅检索来自瑞士且比赛名次在领奖台上的车手。要获取领奖台次数，对结果进行分组并计算领奖台计数。排序基于领奖台次数：

```
using (var data = new Formula1Entities())
{
    var query = from r in data.Racers
                from rr in r.RaceResults
                where rr.Position <= 3 && rr.Position >= 1 &&
                r.Country == "Switzerland"
                group r by r.Id into g
                let podium = g.Count()
                orderby podium descending
                select new
                {
                    Racer = g.FirstOrDefault(),
                    Podiums = podium
                };
    foreach (var r in query)
    {
        Console.WriteLine("{0} {1} {2}", r.Racer.FirstName, r.Racer.LastName,
            r.Podiums);
    }
}
```

运行应用程序时，将返回三位瑞士车手的姓名：

- Clay Regazzoni 28
- Jo Siffert 6
- Rudi Fischer 2

### 将数据写入数据库

从存储中读取、搜索和筛选数据只是数据密集型应用程序通常需要处理的工作的一部分。将更改的数据写回存储是你需要知道的另一部分。本节介绍对象跟踪（对象上下文的一项服务和基础）、对象上下文如何了解对象的更改、如何将对象附加到上下文并从中分离对象，以及对象上下文如何利用对象的状态来保存实体对象。

#### 对象跟踪

要使从存储中读取的数据能够被修改和保存，实体在加载后必须被跟踪。这还要求对象上下文知道实体是否已从存储中加载。如果多个查询访问相同的记录，对象上下文需要返回已加载的实体。对象上下文使用 ObjectStateManager 来跟踪加载到上下文中的实体。

以下示例表明，如果两个不同的查询从数据库返回相同的记录，状态管理器确实知道这一点，并且不会创建新实体。相反，会返回同一个实体。与对象上下文关联的 ObjectStateManager 实例可以通过 ObjectStateManager 属性访问。ObjectStateManager 类定义了一个名为 ObjectStateManagerChanged 的事件，每次向对象上下文添加或删除对象时都会调用该事件。这里，将方法 ObjectStateManager_ObjectStateManagerChanged 分配给该事件，以获取有关更改的信息。

