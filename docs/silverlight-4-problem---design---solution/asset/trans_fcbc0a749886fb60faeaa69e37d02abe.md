

```
#region Extensibility Method Definitions
    partial void OnLoaded();
    partial void OnValidate(System.Data.Linq.ChangeAction action);
    partial void OnCreated();
    partial void OnIdChanging(int value);
    partial void OnIdChanged();
    partial void OnNameChanging(string value);
    partial void OnNameChanged();
    partial void OnCaloriesChanging(System.Nullable<double> value);
    partial void OnCaloriesChanged();
    partial void OnProteinChanging(System.Nullable<double> value);
    partial void OnProteinChanged();
    partial void OnCarbohydrateChanging(System.Nullable<double> value);
    partial void OnCarbohydrateChanged();
    partial void OnFatChanging(System.Nullable<double> value);
    partial void OnFatChanged();
#endregion
```

代码片段 Foods.designer.cs 位于 LINQtoSQLSample 项目中

通过重写 OnValidate 方法，您可以轻松地为生成的实体添加自定义验证逻辑。假设用户创建了一个需要添加到数据库的新食物。您希望确保对象上已输入食物名称。OnValidate 方法提供了一个 System.Data.Linq.ChangeAction 枚举，它将告诉您即将对对象执行什么操作。以下代码对此进行了说明：

```
partial void OnValidate(ChangeAction action)
{
    if (!ValidateFood(this))
        throw new ApplicationException("Validation failed for custom food");
}
```

在此示例中，将调用 ValidateFood 方法，如果验证失败，将抛出 ApplicationException，防止新食物被持久化到数据库。

为了访问这些实体类，您需要使用生成的 DataContext 对象。一旦创建此对象的实例，您就可以轻松使用 LINQ 查询来访问请求的数据。其妙处在于，DataContext 负责打开和关闭数据库连接，以及生成检索请求数据所需的所有必要 T-SQL 语句。这是将这些较新的 ORM 技术用作数据访问层时最重要的功能。您无需创建复杂的 SQL 查询，而是可以专注于以更面向对象的方式请求数据。例如，使用相对简单的 LINQ 查询，您可以轻松检索数据库中包含单词 "RICE" 的所有食物：

```
public List<food> SearchFoods()
{
    List<food> foods = new List<food>();
    using (FoodsDataContext context = new FoodsDataContext())
    {
        var result = (from f in context.foods
                      where f.name.ToUpper().Contains("RICE")
                      select f);

        foods = result.ToList<Food>();
    }
    return foods;
}
```

代码片段 FoodService.svc.cs 位于 LINQtoSQLSample 项目中

尝试在存储过程或嵌入式 T-SQL 中执行此操作将不那么简单，这取决于您对 T-SQL 语法的熟悉程度。但是，您很可能熟悉可用的 .NET 运行时方法，能够使用 IndexOf 等字符串方法来执行数据查询是 LINQ 的一项非常强大的功能。

在 LINQ to SQL 中更新数据与查询数据一样容易。只需几行代码，您就可以将业务对象的更改保存到数据库。您只需更新对象属性并调用 DataContext 的 SubmitChanges 方法，如下所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_66_0.png)

```
public void UpdateFoods()
{
    using (FoodsDataContext context = new FoodsDataContext())
    {
        food firstFood = (from f in context.foods
                          where f.id == 1
                          select f).First<food>();

        firstFood.calories = 100;
        context.SubmitChanges();
    }
}
```

代码片段 FoodService.svc.cs 位于 LINQtoSQLSample 项目中

在断开连接的场景中，例如 Silverlight 客户端调用 Web 服务中的业务逻辑，前面的 SubmitChanges 调用将不起作用。DataContext 在断开连接的场景中不会自动处理更改跟踪。为了在 Silverlight 客户端中使其工作，您需要在提交更改之前添加对 DataContext 的 Attach 方法的调用。LINQ to SQL 支持乐观并发来执行数据库更新。在使用 LINQ to SQL 处理并发问题时，有几个选项需要考虑。如果数据库表中已有时间戳字段，LINQ to SQL 在处理并发问题时将使用它。在这种情况下，调用 Attach 方法时将传递 True 值，如果发生冲突，将抛出 ChangeConflictException。以下代码对此进行了演示：

```
public bool UpdateCustomFood(food customFood)
{
    bool result = false;

    using (DataLayerDataContext context = new DataLayerDataContext())
    {
        context.foods.Attach(customFood, true);
        try
        {
            context.SubmitChanges();
            result = true;
        }
        catch (ChangeConflictException e)
        {
            // Handle the change conflict here
        }
        return result;
    }
}
```

现在，如果没有可用的时间戳，您有几个选择。您可以同时传入新对象的副本和原始对象，也可以选择让 LINQ to SQL 完全忽略并发。以下是同一更新方法，它会将原始对象的副本连同更新后的版本一起发送回去：

```
public bool UpdateCustomFood(Food original, Food updated)
{
    bool result = false;
    using (DataLayerDataContext context = new DataLayerDataContext())
    {
        context.foods.Attach(original, false);
        original.name = updated.name;
        try
        {
            context.SubmitChanges();
            result = true;
        }
        catch (ChangeConflictException e)
        {
            // Handle the change conflict here
        }
        return result;
    }
}
```

在此示例中，Attach 方法的参数为 false，这告诉 LINQ to SQL 您正在附加原始未修改对象的副本。

如果您决定不想担心并发问题怎么办？在 FitnessTrackerPlus 应用程序中，并发确实不是问题，因为每个操作都是基于单个用户的。没有多个用户会修改同一条记录的情况。在这种情况下，最好让 LINQ to SQL 完全忽略并发问题。如果您查看 DBML 设计器中数据库表列的属性，您会看到一个名为 UpdateCheck 的属性。您可以选择表中的所有列并将此值设置为 Never。这将告诉 LINQ to SQL 忽略所有并发检查。虽然您可以这样做，但对于 FitnessTrackerPlus 来说，大多数业务线应用程序都必须处理并发问题，因此在您自己的解决方案中，您很可能会保留此属性，要么在数据库表中添加时间戳字段，要么在调用 SubmitChanges 之前将对象的原始版本和修改版本都传递给 DataContext 的 Attach 方法。

好吧，LINQ to SQL 作为潜在的数据访问层看起来很棒。您可能会问，这里有什么陷阱呢。陷阱在于，LINQ to SQL 只有一个提供程序，即 SQL Server。虽然曾经似乎未来版本的 LINQ to SQL 将是可扩展的并允许第三方驱动程序支持，但这并未发生。由于从未进行过可扩展性修改，LINQ to SQL 甚至现在也仅支持使用 SQL Server 数据库。显然，在设计应用程序时，这是一个需要考虑的重要事项；如果您需要一个支持 Oracle、MySQL 或任何其他数据库的数据访问层，您将无法使用这个出色的工具。

## 实体框架

实体框架是 .NET 编程中可用的最新数据访问层技术。实体框架有许多重要优势，其中之一是能够将底层数据存储更改为 SQL Server 以外的其他数据库。第三方数据库支持正在开始获得关注，在撰写本文时，您可以找到 Oracle、DB2、MySQL 等数据库的实体框架提供程序。还应指出，尽管来自 Redmond 的官方回应是 LINQ to SQL 将继续受到支持，并且平台增强将基于客户反馈进行，但 Microsoft 已围绕实体框架规划了许多新的 .NET 4 技术。在对技术平台（尤其是数据访问层）进行任何投资之前，您应始终考虑平台的未来支持。在尝试了解实体框架功能时，快速比较 LINQ to SQL 提供的功能以确定哪种技术选择适合您的应用程序会很有帮助。表 2-2 涵盖了 LINQ to SQL 和实体框架之间的一些主要区别。

表 2-2：LINQ to SQL 与实体框架

| 功能 | LINQ to SQL | 实体框架 |
| :--- | :--- | :--- |
| 数据库支持 | SQL Server | SQL Server、Oracle、DB2、Sybase、MySQL 以及通过自定义提供程序支持的任何其他第三方数据库 |
| 映射功能 | 1:1 表到实体映射 | 能够将实体映射到多个表，从而与底层数据库架构完全分离 |
| N:N | 不支持 N:N 关系，需要中间表来提供支持 | 支持 N:N 关系 |
| 继承 | 完全支持 | 完全支持 |

