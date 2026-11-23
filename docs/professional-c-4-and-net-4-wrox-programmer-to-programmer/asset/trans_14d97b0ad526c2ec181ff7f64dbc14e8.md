

| OBJECTQUERY<T> - 查询生成器方法 | 描述 |
|---|---|
| OfType() | 此方法指定仅返回特定类型的实体。这对于 TPH 关系非常有用。 |
| OrderBy() | 此方法用于定义实体的排序顺序。 |
| Select() SelectValue() | 这些方法返回结果的投影。Select() 以 DbDataRecord 的形式返回结果项。SelectValue() 返回由泛型参数 TResultType 定义的标量值或复杂类型值。 |
| Skip() Top() | 这些方法对于分页很有用。使用 Skip() 方法跳过指定数量的项，并使用 Top() 方法获取指定数量的项。 |
| Intersect() Union() UnionAll() | 这些方法用于合并两个查询。Intersect() 返回仅包含两个查询中都可用的结果的查询。Union() 合并查询并删除重复项的完整结果集。UnionAll() 也包含重复项。 |

让我们看一个如何使用这些查询生成器方法的示例。在下一个代码片段中，车手使用 Where() 方法进行过滤，仅返回来自 USA 的车手；OrderBy() 方法首先根据获胜次数指定降序排序，然后根据出赛次数排序。最后，使用 Top() 方法，结果中仅包含前三名车手：

```
using (var data = new Formula1Entities())
{
    string country = "USA";
    ObjectQuery<Racer> racers = data.Racers.Where("it.Country = @Country",
        new ObjectParameter("Country", country))
        .OrderBy("it.Wins DESC, it.Starts DESC")
        .Top("3");
    foreach (var racer in racers)
    {
        Console.WriteLine("{0} {1}, wins: {2}, starts: {3}",
            racer.Firstname, racer.Lastname, racer.Wins, racer.Starts);
    }
}
```

代码片段 Formula1Demo/Program.cs

此查询的结果如下：

```
Mario Andretti, wins: 12, starts: 128
Dan Gurney, wins: 4, starts: 87
Phil Hill, wins: 3, starts: 48
```

## 更新

从存储中读取、搜索和过滤数据只是通常需要在数据密集型应用程序中完成的工作的一部分。将更改的数据写回存储是你需要知道的另一部分。

以下部分涵盖这些主题：

- 对象跟踪
- 更改信息
- 附加和分离实体
- 存储实体更改

### 对象跟踪

为了允许从存储中读取的数据被修改和保存，实体在加载后必须被跟踪。这还要求对象上下文知道实体是否已从存储中加载。如果多个查询正在访问相同的记录，对象上下文需要返回已加载的实体。

对象上下文使用 ObjectStateManager 来跟踪加载到上下文中的实体。

以下示例证明，如果执行两个不同的查询并从数据库返回相同的记录，状态管理器会意识到这一点且不会创建新实体。相反，会返回同一个实体。与对象上下文关联的 ObjectStateManager 实例可以通过 ObjectStateManager 属性访问。ObjectStateManager 类定义了一个名为 ObjectStateManagerChanged 的事件，每当对象从对象上下文中添加或移除时都会调用该事件。在此，将方法 ObjectStateManager_ObjectStateManagerChanged 分配给该事件以获取更改信息。

使用两个不同的查询来返回实体对象。第一个查询获取来自奥地利且姓氏为 Lauda 的第一位车手。第二个查询请求来自奥地利的车手，按获胜次数对车手进行排序，并获取第一个结果。事实上，那是同一位车手。为了验证返回的是同一个实体对象，使用方法 Object.ReferenceEquals() 来验证两个对象引用是否确实引用同一个实例：

```csharp
private static void TrackingDemo()
{
    using (var data = new Formula1Entities())
    {
        data.ObjectStateManager.ObjectStateManagerChanged +=
            ObjectStateManager_ObjectStateManagerChanged;
        Racer nikil1 = data.Racers.Where("it.Country='Austria' && it.Lastname='Lauda'").
            First();
        Racer nikil2 = data.Racers.Where("it.Country='Austria'").
            OrderBy("it.Wins DESC").First();
        if (Object.ReferenceEquals(nikil1, nikil2))
        {
            Console.WriteLine("the same object");
        }
    }
}

static void ObjectStateManager_ObjectStateManagerChanged(object sender,
    CollectionChangeEventArgs e)
    {
        Console.WriteLine("Object State change - action: {0}", e.Action);
        Racer r = e.Element as Racer;
        if (r != null)
            Console.WriteLine("Racer {0}", r.Lastname);
    }
```

运行应用程序，你可以看到 ObjectStateManager 的 ObjectStateManagerChanged 事件只发生一次，且引用 nikil1 和 nikil2 确实相同：

对象状态更改 – 操作：Add
车手 Lauda
相同的对象

### 更改信息

对象上下文也能感知实体的更改。以下示例从对象上下文添加和修改一名车手，并获取更改信息。首先，使用 ObjectSet<T> 类的 AddObject() 方法添加一名新车手。此方法会添加带有 EntityState.Added 信息的新条目。接下来，查询姓氏为 Alonso 的车手。使用此实体类，递增属性，然后用 EntityState.Modified 信息标记该实体。最后，查询 ObjectStateManager 获取所有更改的条目以及关于接口实现 INotifyPropertyChanged 的当前信息。此接口在实体基类 StructuralObject 中实现。ObjectStateManager 附加到 PropertyChanged 事件，每当属性更改时都会触发该事件。

要获取所有添加或修改的实体对象，可以调用 ObjectStateManager 的 GetObjectStateEntries() 方法并传递一个 EntityState 枚举值，如这里所示。此方法返回一组 ObjectStateEntry 对象，用于保存有关实体的信息。辅助方法 DisplayState 遍历此集合以提供详细信息。

你也可以通过将 EntityKey 传递给 GetObjectStateEntry() 方法来获取单个实体的状态信息。EntityKey 属性可用于实现 IEntityWithKey 接口的实体对象（基类 EntityObject 即为例）。返回的 ObjectStateEntry 对象提供 GetModifiedProperties() 方法，你可以读取所有已更改的属性值，并通过 OriginalValues 和 CurrentValues 索引器访问属性的原始值和当前值：

```csharp
private static void ChangeInformation()
{
    using (var data = new Formula1Entities())
    {
        var jaime = new Racer
        {
            Firstname = "Jaime",
            Lastname = "Alguersuari",
            Country = "Spain",
            Starts = 0
        };
        data.Racers.AddObject(jaime);
        Racer fernando = data.Racers.Where("it.LastName='Alonso'").First();
        fernando.Starts++;
        data.ObjectStateManager.GetObjectStateEntry(EntityState.Added);
        data.ObjectStateManager.GetObjectStateEntries(EntityState.Added);
        DisplayState(EntityState.Added.ToString(),
            data.ObjectStateManager.GetObjectStateEntries(EntityState.Modified));
        ObjectStateEntry entry = data.ObjectStateManager.GetObjectStateEntry(fernando.EntityKey);
        Console.WriteLine("state of Fernando: {0}",
            stateOfFernando.State.ToString());
        foreach (string modifiedProp in fernando.GetModifiedProperties())
        {
            Console.WriteLine("modified: {0}", modifiedProp);
            Console.WriteLine("original: {0}",
                stateOfFernando.OriginalValues[modifiedProp]);
            Console.WriteLine("current: {0}",
                stateOfFernando.CurrentValues[modifiedProp]);
        }
    }
}
static void DisplayState(string state, IEnumerable<ObjectStateEntry> entries)
{
    foreach (var entry in entries)
    {
```

