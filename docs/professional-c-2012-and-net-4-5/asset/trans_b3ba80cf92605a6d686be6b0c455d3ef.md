

![](img/9fdff676649c44eb6299d9627f96c2c3_1037_0.png)

图 33-4

此映射可以使用设计器定义。映射详细信息可以使用图 33-5 所示的“映射详细信息”对话框进行配置。具体类类型的选择基于 Condition 元素，该元素由选项 Maps to Payments When Type = CREDITCARD 定义。类型根据 Type 列的值进行选择。选择类型的其他选项也是可能的；例如，您可以验证某列是否不为 null。

![](img/9fdff676649c44eb6299d9627f96c2c3_1037_1.png)

图 33-5

现在可以根据映射遍历 Payments 表中的数据，并返回不同的类型（代码文件 PaymentsDemo/Program.cs）：

```
using (var data = new PaymentsEntities())
{
    foreach (var p in data.Payments)
    {
        Console.WriteLine("{0}, {1} - {2:C}", p.GetType().Name, p.Name,
            p.Amount);
    }
}
```

运行应用程序将从数据库返回两个 CashPayment 对象和一个 CreditCardPayment 对象：

CreditCardPayment, Gladstone - $22.00
CashPayment, Donald - $0.50
CashPayment, Scrooge - $80,000.00

使用 OfType 方法可以轻松获取特定类型的结果：

```
foreach (var p in data.Payments.OfType<CreditCardPayment>())
{
    Console.WriteLine("{0}, {1}, {2}", p.Name, p.Amount, p.CreditCard);
}
```

此查询生成的 T-SQL 语句非常高效，可使用 WHERE 子句筛选类型，因为它是从模型定义的：

```
SELECT
'0X0' AS [C1],
[Extent1].[Id] AS [Id],
[Extent1].[Amount] AS [Amount],
[Extent1].[Name] AS [Name],
[Extent1].[Number] AS [Number],
FROM [dbo].[Payments] AS [Extent1]
WHERE [Extent1].[Type] = N'CREDITCARD'
```

## 每类一张表

使用 TPT 时，一张表映射到一个类型。Formula1 数据库包含表 Racers、RaceResults、Races 和 Circuits 的架构。RaceResults 表通过外键 RacerId 与 Racers 表存在关系；Races 表通过外键 CircuitId 与 Circuits 表存在关系。

图 33-6 显示了实体类型 Racer、RaceResult、Race 和 Circuit。存在多个一对多关系。

![](img/9fdff676649c44eb6299d9627f96c2c3_1038_0.png)

图 33-6

您可以使用下一个代码块中所示的两次迭代来访问客户及其订单（ProgramDemo/Program.cs）。首先，访问 Racer 对象，并将 FirstName 和 LastName 属性的值写入控制台。然后，通过使用 Racer 类的 RaceResults 属性访问所有比赛结果。相关订单是延迟加载的，以便访问该属性，因为在 ObjectContext 中，ContextOptions.LazyLoadingEnabled 属性设置为 true：

```
using (var data = new NormalEntities())
{
    foreach (var racer in data.Racers)
    {
        Console.WriteLine("{0} {1}", racer.FirstName, racer.LastName);
        foreach (var raceResult in racer.RaceResults)
        {
            Console.WriteLine("{0} ({1:d}) {2}", raceResult.Race.Circuit.Name,
                raceResult.Race.Date, raceResult.Position);
        }
    }
}
```

在幕后，使用 RelationshipManager 类来访问关系。可以通过将实体对象强制转换为接口 IEntityWithRelationships 来访问 RelationshipManager 实例，如您在类 Customer 的设计器生成的属性 Orders 中所见（代码文件 ProgramDemo/ProgramModel.Designer.cs）。该接口由类 EntityObject 显式实现。RelationshipManager 属性返回一个与实体对象一端关联的 RelationshipManager。另一端通过调用方法 GetRelatedCollection 定义。第一个参数 FormalModel_FK_RaceResults_Racers 是关系的名称，第二个参数 RaceResults 定义目标角色的名称：

```
public EntityCollection<RaceResult> RaceResults
{
    get
    {
        return ((IEntityWithRelationships)this).RelationshipManager
            .GetRelatedCollection<RaceResult>(
            "FormalModel.FK_RaceResults_Racers", "RaceResults");
    }
    set
    {
        if (value != null)
        {
            ((IEntityWithRelationships)this).RelationshipManager
                .InitializeRelatedCollection<RaceResult>(
                "FormalModel.FK_RaceResults_Racers", "RaceResults", value);
        }
    }
}
```

## 惰性、显式和立即加载

使用设计器的默认设置时，关系在请求时进行惰性加载。设计器将 ContextOptions 中的属性 LazyLoadingEnabled 设置为 true。您还有其他选项。关系也可以立即加载或显式加载。

立即加载意味着关系在加载父对象的同时加载。添加对 Include 方法的调用后，比赛结果、与比赛结果关联的比赛以及与比赛关联的电路将立即加载。Include 方法可用于 ObjectSet<TEntity> 类型（Racer 属性的类型为 ObjectSet<Racer>），并接收此关系名称。在 foreach 循环中访问 RaceResults 属性，您可以看到一直到电路信息的所有信息都已显示。

```
foreach (var racer in data.Racers.Include("RaceResults.Race.Circuit"))
{
    Console.WriteLine("{0} {1}", racer.FirstName, racer.LastName);
    foreach (var raceResult in racer.RaceResults)
    {
        Console.WriteLine("{0} {1:d} {2}", raceResult.Race.Circuit.Name,
            raceResult.Race.Date, raceResult.Position);
    }
}
```

立即加载的优势在于，如果需要所有相关对象，则对数据库的请求更少。当然，如果不需要所有相关对象，则更倾向于使用惰性或显式加载。

显式加载需要对 EntityCollection<T> 类的 Load 方法进行显式调用。使用此方法，可以将选项 LazyLoadingEnabled 设置为 false。使用以下代码片段，如果未使用 IsLoaded 属性加载订单，则将使用 Load 方法加载订单：

```
if (!racer.RaceResults.IsLoaded)
    racer.RaceResults.Load();
```

Load 方法的一个重载接受 MergeOption 枚举。可能的值在以下表中解释：

| MERGEOPTION 值 | 说明 |
|---|---|
| AppendOnly | 这是默认值。新实体将被追加；对象上下文中现有的实体不会被修改。 |
| NoTracking | 用于跟踪实体对象更改的 ObjectStateManager 不会被修改。 |
| OverwriteChanges | 实体对象的当前值将被存储中的值替换。 |
| PreserveChanges | 对象上下文中实体对象的原始值将被存储中的值替换。 |

## 查询数据

实体框架提供了多种查询数据的方式：实体 SQL（T-SQL 的扩展）；使用帮助器方法创建实体 SQL；以及 LINQ。本节将讨论所有这些变体。

### 实体 SQL

实体 SQL 通过添加类型来增强 T-SQL。此语法不需要联接，因为可以使用实体关联来代替。您可以使用 EntityClient，这是一个用于访问实体框架的低级 API。此 API 实现为 ADO.NET 提供程序。EntityClient 提供 EntityConnection、EntityCommand、EntityParameter 和 EntityDataReader 类，这些类派生自基类 DbConnection、DbCommand、DbParameter 和 DbDataReader。

您可以使用这些类，就像使用第 32 章中描述的 ADO.NET 类一样，只不过需要特殊的连接字符串，并且使用实体 SQL 而不是 T-SQL 来访问 EDM。

与数据库的连接通过 EntityConnection 完成，它需要一个实体连接字符串。该字符串借助 System.Configuration 命名空间中的 ConfigurationManager 类从配置文件中读取。EntityConnection 类的 CreateCommand 方法返回一个 EntityCommand。EntityCommand 的命令文本通过 CommandText 属性分配，并需要实体 SQL 语法。FormulaEntities.Racers 在 FormulaEntities CSDL 定义的 EntityContainer 元素中定义，Racers EntitySet 从 Racers 表获取所有赛车手。Command.ExecuteReader 返回一个逐行读取的数据读取器（代码文件 QueryDemo/Program.cs）：

```
string connectionString =
    ConfigurationManager.ConnectionStrings["FormulaEntities"]
    .ConnectionString;
var connection = new EntityConnection(connectionString);
await connection.OpenAsync();
EntityCommand command = connection.CreateCommand();
command.CommandText = @"[FormulaEntities].[Racers]";
DbDataReader reader = await command.ExecuteReaderAsync(
    CommandBehavior.SequentialAccess | CommandBehavior.CloseConnection);
while (await reader.ReadAsync())
{
    Console.WriteLine("{0} {1}", reader["FirstName"], reader["LastName"]);
}
reader.Close();
```

让我们看看更多实体 SQL 语法选项。这里仅显示了几个选项，以帮助您开始使用实体 SQL。在 MSDN 文档中可以找到完整参考。

前面的示例展示了实体 SQL 如何使用 EntityContainer 和 EntitySet 中的 CSDL 定义——例如，使用 FormulaEntities.Racers 从表 Racers 获取所有赛车手。

与检索所有列不同，您还可以使用 EntityType 的 Property 元素。这可能看起来与上一章中使用的 T-SQL 查询非常相似：

```
EntityCommand command = connection.CreateCommand();
command.CommandText =
    @"SELECT Racers.FirstName, Racers.LastName FROM FormulaEntities.Racers";
DbDataReader reader = await command.ExecuteReaderAsync(
    CommandBehavior.SequentialAccess | CommandBehavior.CloseConnection);
while (await reader.ReadAsync())
{
    Console.WriteLine("{0} {1}", reader.GetString(0), reader.GetString(1));
}
reader.Close();
```

实体 SQL 中没有 SELECT *。之前通过请求 EntitySet 检索了所有列。使用 SELECT VALUE 也可以获取所有列，如下一个代码片段所示。此代码使用带有 WHERE 的筛选器来仅检索特定赛车手。请注意，CommandText 使用 @ 字符指定参数——但是，添加到 Parameters 集合的参数不使用 @ 字符来向同一参数写入值：

```
EntityCommand command = connection.CreateCommand();
command.CommandText =
    "SELECT VALUE it FROM [FormulaEntities].[Racers] AS it " +
    "WHERE it.Nationality = @Country";
command.Parameters.AddWithValue("Country", "Austria");
```

现在让我们切换到对象上下文和映射功能，但继续使用实体 SQL。借助查询生成器方法，可以更轻松地创建实体 SQL，如下文所述。

