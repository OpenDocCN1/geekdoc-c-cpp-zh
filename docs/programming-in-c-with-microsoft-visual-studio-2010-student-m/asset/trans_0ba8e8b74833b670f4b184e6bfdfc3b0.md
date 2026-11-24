

Join 方法返回一个 IQueryable 集合，你可以将其与其他 LINQ 扩展方法（例如 Select、Where 和 OrderBy）配合使用。

问题：在以下代码示例中，result 对象包含什么？

```
IEnumerable<CellPhone> phones = new[] {
    new CellPhone { ID = 1, Make="...", Model="...", NetworkID=1},
    new CellPhone { ID = 2, Make="...", Model="...", NetworkID=1},
    new CellPhone { ID = 3, Make="...", Model="...", NetworkID=2},
};

IEnumerable<CellPhoneNetwork> networks = new[] {
    new CellPhoneNetwork { ID =1, Name="..."},
    new CellPhoneNetwork { ID =2, Name="..."}
};

var result = phones.
    Select(p => p).
    Join(networks,
    p => p.NetworkID,
    n => n.ID,
    (p, n) => new { p.Make, p.Model, n.Name });
```

## 使用 C# LINQ 查询运算符

LINQ 查询运算符提供类似于 SQL 子句的简写语法

```
IEnumerable<string> customerLastNames =
    customers.Select(cust => cust.LastName);
```

```
IEnumerable<string> customerLastNames =
    from cust in customers
    select cust.LastName;
```

每个 LINQ 扩展方法都有对应的查询运算符

```
var customersOver25 = from cust in customers
    where cust.Age > 25 select cust;
...
var sortedCustomers = from cust in customers
    orderby cust.FirstName select cust;
...
var customersGroupedByAge = from cust in customers
    group cust by cust.Age;
```

### 关键点

在 System.Linq 命名空间中定义的 LINQ 扩展方法和类型非常强大，但语法可能相当繁琐，并且容易引入难以发现和纠正的微妙错误。

C# 的设计者认识到这一事实，并通过一系列作为 C# 语言一部分的 LINQ 查询运算符，提供了使用 LINQ 的替代方法。LINQ 查询运算符提供类似于 SQL 子句的简写语法；这些运算符公开与等效扩展方法相同的功能。在编译时，简写语法会被编译为使用 LINQ 扩展方法的等效代码。

例如，你已经了解了如何使用 Select 扩展方法从 Customer 对象数组中投影姓氏列表，如以下代码示例所示。

```
IEnumerable<string> customerLastNames =
    customers.Select(cust => cust.LastName);
```

但是，你可以使用 from、in 和 select 查询运算符来实现相同的结果，如以下代码示例所示。

```
IEnumerable<string> customerLastNames =
from cust in customers
select cust.LastName;
```

查询运算符方法更加直观，更易于遵循。你可以将此语句读作“从客户集合中的客户记录，选择 LastName 字段。”

> **注意：** 如果你熟悉 SQL，请注意 LINQ 查询中子句的顺序不同；from 子句始终位于 select 子句之前。

与扩展方法一样，你可以利用匿名类型并派生新实体来存储原始数据集中的字段子集。以下代码示例展示了如何使用查询运算符和匿名类型。

```
var custs =
from cust in customers
select new { cust.FirstName, cust.LastName };
```

## LINQ 扩展方法与 C# LINQ 查询运算符

每个 LINQ 扩展方法都有对应的查询运算符。以下列表比较了 Where、OrderBy、GroupBy 和 Join 扩展方法的语法，并显示了等效的查询运算符：

- 以下代码示例说明了 Where 扩展方法和 where 查询运算符。

```
[Where extension method example]
var customersOver25 =
customers.Where(cust => cust.Age > 25);
```

```
[where query operator example]
var customersOver25 =
from cust in customers
where cust.Age > 25
select cust;
```

**注意：** 当你使用查询运算符时，**select** 子句是必需的。前面的示例使用 **select** 子句来检索每个匹配 **Customer** 对象中的完整字段集。

- 以下代码示例说明了 OrderBy 扩展方法和 orderby 查询运算符。

```
[OrderBy extension method example]
var sortedCustomers =
    customers.OrderBy(cust => cust.FirstName);
```

```
[orderby query operator example]
var sortedCustomers =
    from cust in customers
    orderby cust.FirstName
    select cust;
```

- 以下代码示例说明了 GroupBy 扩展方法和 groupby 查询运算符。

```
[GroupBy extension method example]
var customersGroupedByAge = customers.GroupBy(cust => cust.Age);
```

```
[groupby query operator example]
var customersGroupedByAge =
    from cust in customers
    group cust by cust.Age;
```

- 以下代码示例说明了 Join 扩展方法和 join 查询运算符。

```
[Join extension method example]
var customersAndCountries =
    customers.Join(
    companies,
    cust => cust.CompanyName,
    comp => comp.CompanyName,
(cust, comp) => new
{
    cust.FirstName,
    cust.LastName,
    comp.Country
});
```

```
[join query operator example]
var customersAndCountries1 =
    from cust in customers
    join comp in companies
    on cust.CompanyName equals comp.CompanyName
    select new {cust.FirstName, cust.LastName, comp.Country};
```

你还可以对使用查询运算符的 LINQ 查询返回的结果执行聚合计算。使用 LINQ 查询运算符的查询返回可枚举结果集。要使用 Count、Max、Min 和 Distinct 等聚合方法，必须将 LINQ 查询括在括号中，然后应用相应的方法。以下代码示例展示了如何在使用查询运算符的简单查询中使用 Count 扩展方法。

```
var customerCount =
    (from cust in customers
    select cust).Count();
```

你可以采用相同的方法来处理其他汇总扩展方法。以下列表提供了如何将 Max、Min 和 Distinct 扩展方法与查询运算符一起使用的示例：

- 以下代码示例说明了如何使用 Max 扩展方法获取最年长客户的年龄。

```
var maxAge =
    (from cust in customers
    select cust.Age).Max();
```

- 以下代码示例说明了如何使用 Min 扩展方法获取最年轻客户的年龄。

```
var minAge =
    (from cust in customers
     select cust.Age).Min();
```

- 以下代码示例说明了如何使用 Distinct 扩展方法获取所有可能年龄的列表，并删除重复值。

```
var possibleAges =
    (from cust in customers
     select cust.Age).Distinct();
```

问题：在以下代码示例中，两个查询是否等效？

```
IEnumerable<double> payments =
    new[] { 232.12, 8378.53, 66.01, 4312.11, 156.00 };

var queryOperatorResult =
    (from payment in payments
     where payment > 100 && payment < 500
     select payment).Max();

var extensionMethodResult =
    payments.Where(payment => payment > 100 && payment < 500).Max();
```

## 补充阅读

有关 LINQ 查询运算符的更多信息，请参阅 [LINQ 查询语法与方法语法 (C#) 页面](http://go.microsoft.com/fwlink/?LinkId=192980)。

## 查询的延迟和提前求值

你的应用程序不会在执行 LINQ 查询时构建集合

此策略称为延迟求值。

```
var usCompanies = from a in companies
where String.Equals(a.Country, "United States")
select a.CompanyName;
.......................................... Data not retrieved yet
foreach (string name in usCompanies)
{
.......................................... Data retrieved now
Console.WriteLine(name);
}
```

你可以通过使用 ToList 和 ToArray 等扩展方法来强制提前求值查询

提前求值会创建数据的静态副本

### 关键点

当你使用 LINQ 定义可枚举集合时，无论是使用 LINQ 扩展方法还是使用查询运算符，应用程序都不会在执行 LINQ 扩展方法或查询运算符时构建集合；数据仅在你遍历集合时才会被检索。这意味着，在执行 LINQ 查询后但在检索查询标识的数据之前，原始集合中的数据可能会发生变化；你始终会获取最新的数据。例如，以下代码示例中的查询定义了一个美国公司的可枚举集合。

```
var usCompanies = from a in companies
where String.Equals(a.Country, "United States")
select a.CompanyName;
```

companies 数组中的数据不会被检索，where 子句中指定的任何条件也不会被求值，直到你遍历 usCompanies 集合，如以下代码示例所示。

