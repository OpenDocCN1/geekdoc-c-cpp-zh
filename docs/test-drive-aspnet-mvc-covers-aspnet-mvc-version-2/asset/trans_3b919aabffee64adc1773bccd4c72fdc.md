

## 指定其他条件

你可以通过指定 Expression 类及其一个或多个方法来添加其他条件。例如，如果你想返回所有主题为 "Work" 的 Todo，可以使用 Expression.Eq( x => x.Topic.Title == "Work") 来实现。或者，NHibernate 有其自身的完整查询语言，称为 Hibernate 查询语言（HQL）。HQL 提供了更强大的查询语法。对于更复杂的查询和运行时间更长的查询，这是推荐的方法。CreateCriteria() 更适合某些动态查询。* NHibernate 的 LINQ 提供者是表达查询条件的另一种方式，它允许你使用 LINQ 语法来查询 NHibernate。

```
Download persistingmodels/BaseRepository.cs

Line 1
public abstract class BaseRepository<T>
{
    protected readonly ISession session;

    protected BaseRepository(ISession session)
    {
        this.session = session;
    }

    public virtual void SaveOrUpdate(T model)
    {
        session.SaveOrUpdate(model);
    }
}
```

首先，我们需要处理第 5 行上的构造函数。这简化了每个仓库的构造函数，因为所有仓库都使用 ISession。通过将其声明为受保护成员，我们允许继承基类的仓库访问它。接下来，我们将通过委托给 NHibernate 处理创建或更新的方法（第 10 行）来实现创建方法。使用带有 T 的泛型可以防止我们从一种类型强制转换为另一种类型。将此放在 BaseRepository 中可以使其子类更加简洁。所有公共方法都需要使用 virtual 关键字。这是因为最终我们将使用 Rhino Mocks 来模拟仓库，而它要求方法是 virtual 的。同样，当我们有一个类，例如 Todo，其方法和属性也必须是 virtual。Rhino Mocks 和 NHibernate 都使用一种称为动态代理（dynamic proxy）的技术，它允许在运行时生成与常规类行为不同的 C# 类。现在让我们进入 TodoRepository，它将继承自 BaseRepository。

```
Download persistingmodels/TodoRepository.cs
public class TodoRepository : BaseRepository<Todo>
{
    public TodoRepository(ISession session) : base(session) { }

    public virtual IList<Todo> GetAll()
    {
        return session.CreateCriteria(typeof (Todo)).List<Todo>();
    }
}
```

由于大部分内容都抽象到了基类中，我们只需要在 TodoRepository 中实现一个方法。在第 7 行，我们使用 NHibernate 方法 CreateCriteria(type typeOfModel) 来指定我们想要返回的 Todo 类型的约束。在此示例中，我们感兴趣的是所有 Todo，因此不添加任何其他限制。调用 List<Todo>() 将结果转换为 Todo 列表。这段代码使测试的两个条件都通过。既然这行得通了，让我们继续编辑现有的 Todo 以进行持久化。

## 8.5 编辑模型

由于我们的 TodoRepository 已经通过 SaveOrUpdate() 处理编辑，我们只需要确保它基于我们的映射正常工作。

```
Download persistingmodels/TodoRepositoryTest.cs
[Test]
public void Should_Edit()
{
    var originalTodo = CreateTodo();
    session.Clear();

    var toModify = repository.Get(originalTodo.Title);
    toModify.Outcome = "Get Update working";
    repository.SaveOrUpdate(toModify);

    session.Flush();
    session.Clear();

    var actual = (IList)repository.GetAll();
```

## Joe 问道...

### 你的接口在哪里？

大多数时候，当你看到仓库模式的实现时，你会看到大量匹配的接口。例如，TodoRepository 将实现 ITodoRepository。这会导致代码导航混乱，因为当你在 IDE 中跟踪代码时，你会被带到接口，而不是具体实现。拥有所有这些接口也违背了我们将接口作为语言特性的真正原因。接口用于当你对常见问题有多个实现时。说到仓库模式，大多数应用程序使用单一 ORM。

你会看到每个仓库都有一个接口的原因源于旧模拟框架的局限性。像 NMock* 这样的模拟框架只能模拟接口。幸运的是，我们使用的是 Rhino Mocks，它允许你模拟任何带有 virtual 方法的东西。这就是为什么对于 GetOrganized，我们不会继续这种无用接口的泛滥。

- http://www.nmock.org

```
Assert.Contains(toModify, actual);
Assert.IsFalse(actual.Contains(originalTodo));
}
```

要测试编辑是否有效，我们需要创建一个新的 Todo。然后我们从数据库重新加载它，对其进行一些修改，并再次保存。我们将验证这些更改是否已提交到数据库。在第 4 行，我们创建测试 Todo。创建模型后，我们需要在第 6 行清除 NHibernate Session 缓存。Clear() 方法移除缓存中的所有项目，允许我们模拟更改正在被持久化到数据库。从数据库重新加载 Todo 后，我们修改其 Outcome 并在第 10 行保存更改。我们显式刷新并清除会话，以确保编辑被写回数据库。然后我们重新加载它们并断言我们所做的更改已发生。我们还检查原始 Todo 不再存在，以排除创建两个 Todo 而不是更新现有 Todo 的情况。测试需要在第 8 行添加一个新方法 GetAll()，我们需要在 BaseRepository 中实现它才能使测试编译通过。

```
Download persistingmodels/BaseRepository.cs
public virtual T Get(object primaryKey)
{
    return (T) session.Get(typeof (T), primaryKey);
}
```

与我们实现 SaveOrUpdate() 类似，Get() 将其工作委托给 NHibernate ISession 的方法，以根据主键检索单个对象。该方法正常工作后，我们的测试现在已通过。我们的最后一个操作是处理删除 Todo。

## 8.6 删除记录

我们测试删除的方式与测试编辑相同。我们需要创建一个新的 Todo，但这次删除它并验证它不再存在。

```
Download persistingmodels/TodoRepositoryTest.cs
[Test]
public void Should_Delete()
{
    var originalTodo = CreateTodo();
    repository.Delete(originalTodo);
    session.Flush();
    session.Clear();
    Assert.IsEmpty((ICollection) repository.GetAll());
}
```

在第 5 行，我们尝试删除新创建的 Todo。快速刷新并清除会话后，我们调用仓库的 GetAll() 并检查数据库中是否没有项目。为了使此测试通过，我们需要在 BaseRepository 中实现 Delete() 方法。

```
Download persistingmodels/BaseRepository.cs
public virtual void Delete(T model)
{
    session.Delete(model);
}
```

由于这是一个适合泛型操作的候选项，我们将其放在基类中。该方法将删除的责任交给 ISession 来完成从数据库中删除项目的实际工作。仅需这几行代码，我们现在就有一个完全功能的仓库，可以在第 9 章“将仓库与控制器集成”（第 188 页）中使用。

在将 NHibernate 集成到 MVC 之前，让我们先介绍几种在映射类时可能会遇到的其他类型的关系，例如一对多和多对多。

## 8.7 其他 ORM 数据关系

我们已经演示了多对一，即每个 Topic 有许多 Todo。我们将介绍 Web 应用程序中常建模的另外两种重要关系类型。

### 一对多

这是指一个模型拥有另一个模型的集合。例如，如果我们说一个 Todo 可以有多个 Topic，那将是一对多关系。要在 Fluent NHibernate 中表达这一点，我们在类映射构造函数中使用 HasMany() 方法。因此，我们假设的带有多个 Topic 的 Todo 类映射将类似于 HasMany(x => x.Topics)。我们还需要将集合本身添加到 Todo 中才能使其工作。

### 多对多

偶尔，我们需要表达一种双向关系，其中两个模型各自持有另一个模型的集合。一个经典示例是用户和角色。系统中有许多用户，每个用户有一个或多个角色。同样，角色有许多不同的用户。在 Fluent NHibernate 中映射此关系会给我们 HasManyToMany() 方法。用户到角色关系的代码将类似于 HasManyToMany(x => x.Roles)。多对多关系需要创建一个单独的中间数据库表。如果需要，Fluent NHibernate 允许我们通过添加 .WithTableName("UserRoles") 显式命名该表。

NHibernate 的内容远比这里所能涵盖的多，否则会让我们偏离 MVC 太远。我强烈推荐 Fluent NHibernate 网站，以获取其他示例和关于常见数据库设置及高级映射支持的操作指南。5

## 接下来

既然 NHibernate 已设置完毕且我们的仓库已构建，是时候让它们与解决方案的其余部分协同工作了。下一章全部关于

