


## AppData 类

![](img/2f1aa64dd495785f02701c4a6de4cd61_400_0.png)

图 7.9: 应用程序数据对象的结构

通过使用 ToList 运算符对属性进行操作。并且，如果每个对象的键（例如 OrderId）是对象的一个属性，则每个 Dictionary 都可以通过 ToDictionary 运算符从相应的 List 生成。只要键包含在对象中，您就可以始终使用 LINQ 从对象的 List 生成 Dictionary。

要执行应用程序数据与文件之间的序列化和反序列化，我们编写了一个名为 AppToXml 的类。该类执行以下操作：

- 在五个 List 对象中包含应用程序数据
- 将自身序列化到文件并从文件反序列化
- 在其 List 与应用程序的 Dictionary 之间传输数据

清单 7.8 显示了该类的序列化代码。

## 清单 7.8: AppToXml 类的序列化代码

```
using System;
using System.Linq;
using System.Collections.Generic;
using System.IO;
using System.Xml.Serialization;
internal static void WriteAppData(string fullPath)
{
    AppToXml otx = new AppToXml();
    AppData oed = AppData.Current;

    otx.Employees = oed.Employees.Values.ToList<Employee>();
    otx.Customers = oed.Customers.Values.ToList<Customer>();
    otx.Products = oed.Products.Values.ToList<Product>();
    otx.Orders = oed.Orders.Values.ToList<Order>();
    otx.Details = oed.Details;

    FileStream fs = new FileStream(fullPath,
                                    FileMode.Create,
                                    FileAccess.Write);
    XmlSerializer xs =
        new XmlSerializer(typeof(AppToXml));
    xs.Serialize(fs, otx);
    fs.Close();
}

internal static void LoadAppData(string fullPath)
{
    FileStream fs = new FileStream(fullPath,
                                    FileMode.Open,
                                    FileAccess.Read);

    XmlSerializer xs =
        new XmlSerializer(typeof(AppToXml));
    AppToXml otx = (AppToXml)xs.Deserialize(fs);
    fs.Close();
    oed = AppData.Current;
    oed.Clear();

    oed.Employees =
        otx.Employees.ToDictionary(empl => empl.EmployeeID);
    oed.Customers =
        otx.Customers.ToDictionary(cust => cust.CustomerID);
    oed.Products =
        otx.Products.ToDictionary(product => product.ProductID);
    oed.Orders =
        otx.Orders.ToDictionary(order => order.OrderID);
    oed.Details = otx.Details;
}
```

再次注意 => 运算符的用法。短语 (empl => empl.EmployeeID) 表示 EmployeeID 属性将被视为返回对象键值的函数。因此，对于每个 Employee 对象，对该对象的引用将放置在 empl 中，并将计算 empl.EmployeeID 的值，然后将其用作为 Dictionary 键。

因此，即使在与 LINQ 不直接相关的序列化主题中，我们也发现可以从 LINQ 的 ToList 和 ToDictionary 方法中获得帮助，这些方法使我们能够将列表转换为字典，反之亦然。

现在我们可以将应用程序数据与本地文件进行移动，让我们更仔细地检查构成这些数据的对象，特别是使用 LINQ to Objects 的部分。

## 7.2.2.2 业务对象

我们的应用程序中有五个业务对象类：Employee、Customer、Product、Order 和 Detail（每个 Detail 对象表示订单上的一个行项目）。我们将展示比任何其他类更多的 Order 类代码，仅仅是因为它参与的关系比任何其他类都多。我们将重点介绍某些属性定义中 LINQ 的使用以及更改跟踪。这两个主题是相关的，因为更改属性值可以更改对象的状态。就像属性的 set 访问器必须验证正在分配的值一样，它可能需要更新对象的更改状态。其他操作也可能导致对象的更改状态更新。如表 7.2 所示，这些状态更改并不像人们最初预期的那样简单。

表 7.2: 我们业务对象的状态表

| 操作 | 旧状态 | 新状态 |
| :--- | :--- | :--- |
| 从主机数据库检索 | 无 | 不变 |
| 创建 | 无 | 新建 |
| 修改 | 新建 | 无变化 |
| | 不变或已更新 | 已更新 |
| | 已删除或无效 | 无变化或 InvalidOperationException |
| 删除 | 新建 | 无效 |
| | 已删除或无效 | 无变化或 InvalidOperationException |
| | 不变或已更新 | 已删除 |

无效对象是既不存在于应用程序中也不存在于主机数据库中的对象；它们是由于在应用程序将更改推送到数据库之前删除了新对象而产生的，例如“用户改变了主意”。来自无效对象的数据永远不会传递到主机。已删除对象存在于数据库中但不存在于应用程序中。它们在同步期间会导致 DELETE 语句传递到数据库。

新建对象是存在于应用程序中但不存在于主机上的对象。它会导致 INSERT 语句传递到数据库。因此，修改新建对象不会使其成为已更新对象；它仍然是新建对象。已更新对象是与数据库不同步的对象，它会导致 UPDATE 语句传递到数据库。

状态名称是我们自己定义的，与 DataRow 类使用的名称类似。它们在应用程序中定义为一组枚举值：

```
[Flags()]
public enum ObjectState
{
    Unchanged = 1,
    New = 2,
    Updated = 4,
    Active = 7, // Unchanged, New, or Updated.
    Deleted = 8,
    Moot = 16,
    NotActive = 24 // Deleted or Moot.
}
```

为了帮助确定哪些对象是活动的或非活动的，我们编写了一个简单的例程来检查 ObjectState 值并确定它是 Active 还是 NotActive：

```
internal static bool IsActive(ObjectState state)
{
    return (state & ObjectState.Active) != 0;
}
```

由于对象的状态变化部分与更改其属性值相关，我们将从属性开始检查我们的业务对象代码。

## 7.2.3 业务对象属性

我们的业务对象的属性分为两大类：由私有字段支持的读写属性（例如 Order.OrderDate 属性）；以及只读属性，即其值动态生成而非由字段支持的属性。在我们的应用程序中，只读属性用于反映对象之间的关系（例如 Order.Details 属性）以及公开计算值（例如 Order.NetValue）。LINQ 代码将用于在两种场景中生成属性值。

## 7.2.3.1 读写属性

读写属性组需要验证数据并更新状态。为了简化这两个要求的编码，我们为设置属性值编写了两条规则：一条用于 ValueType 数据，另一条用于字符串。ValueType 帮助例程是一个泛型例程，允许用户指定一个值以及可选的最小值和最大值用于验证，以及指向当前值和原始值字段的引用。它在清单 7.9 中显示。

## 清单 7.9: 设置属性值的一个例程

```
internal static void SetValueProperty<T>(
    string fieldName,
    T value,
    T minAllowable,
    T maxAllowable,
    ref T currValue,
    ref T prevValue,
    ref ObjectState state)
{
    if (state == ObjectState.Deleted
        || state == ObjectState.Moot)
    {
        throw new InvalidOperationException
            ("A deleted object cannot be modified.");
    }

    if (value != null)
    {
        IComparable icompValue = (IComparable)value;
        if (((icompValue).CompareTo(minAllowable) < 0)
            || ((icompValue).CompareTo(maxAllowable) > 0))
        {
            throw new ArgumentOutOfRangeException(
                string.Format(
                "(0) must be between {1} and {2}",
                fieldName,
                minAllowable, maxAllowable));
        }
    }

    prevValue = currValue;
    currValue = value;

    if (state == ObjectState.Unchanged)
    state = ObjectState.Updated;
}
```

必须使用 IComparable.CompareTo 例程，因为不存在 ">"、"<" 或 "==" 的泛型实现。

显然，字符串的等效例程是一个非泛型例程。它使用可选的正则表达式参数进行验证，而不是使用最小值和最大值。除此之外，它与 ValueType 设置例程非常相似。我们的 SetStringProperty 方法出现在清单 7.10 中。

## 清单 7.10: 在读写属性值中设置字符串的第二个例程

```
internal static void SetStringProperty(string fieldName,
    string value,
    string regex,
    ref string currValue,
    ref string prevValue,
    ref ObjectState state)
{
    if (!string.IsNullOrEmpty(regex)
        && !new Regex(regex).IsMatch(value))
    {
        throw new ArgumentException(
            string.Format(
            "{0} must match this pattern: {1}",
            fieldName, regex));
    }
}
```

这两个正则表达式用于验证客户 ID 和员工姓名。后者仅限于美国英文字符：

