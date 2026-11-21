

这段代码按字母顺序显示 addresses 表中的公司：

- A Bike Store
- Bike World
- Distant Inn
- Fitness Hotel
- Grand Industries

如果要按降序枚举数据，可以改用 OrderByDescending 方法。如果要按多个键值排序，可以在 OrderBy 或 OrderByDescending 之后使用 ThenBy 或 ThenByDescending 方法。

若要根据一个或多个字段中的共同值对数据进行分组，可以使用 GroupBy 方法。下一个示例展示了如何按国家对 addresses 数组中的公司进行分组：

```
var companiesGroupedByCountry =
    addresses.GroupBy(addr => addr.Country);

foreach (var companiesPerCountry in companiesGroupedByCountry)
{
    Console.WriteLine("Country: {0}\t{1} companies",
        companiesPerCountry.Key, companiesPerCountry.Count());
    foreach (var companies in companiesPerCountry)
    {
        Console.WriteLine("\t{0}", companies.CompanyName);
    }
}
```

到现在，你应该已经识别出这种模式！GroupBy 方法需要一个指定用于分组数据的字段的方法。不过，GroupBy 方法与你迄今所见的其他方法之间存在一些细微差别。

主要注意的是，你不需要使用 Select 方法将字段投影到结果中。GroupBy 返回的可枚举集包含原始源集合中的所有字段，但行会根据 GroupBy 指定的方法所识别的字段，被组织成一组可枚举集合。换句话说，GroupBy 方法的结果是一组组的可枚举集，其中每个组本身都是一组行。在刚才展示的示例中，可枚举集 companiesGroupedByCountry 是一组国家。该集合中的每个项本身都是一个可枚举集合，依次包含每个国家的公司。显示每个国家中公司的代码使用 foreach 循环遍历 companiesGroupedByCountry 集合以依次生成和显示每个国家，然后使用嵌套的 foreach 循环遍历每个国家中的公司集合。请注意，在外层 foreach 循环中，你可以使用每个项的 Key 字段访问正在分组的值，还可以使用 Count、Max、Min 等方法为每个组计算汇总数据。示例代码生成的输出如下：

```
Country: United States 2 companies
A Bike Store
Bike World
Country: Canada 1 companies
Fitness Hotel
Country: United Kingdom 2 companies
Grand Industries
Distant Inn
```

你可以直接在 Select 方法的结果上使用许多汇总方法，例如 Count、Max 和 Min。如果想知道 addresses 数组中有多少家公司，可以使用如下代码块：

```
int numberOfCompanies = addresses.Select(addr => addr.CompanyName).Count();
Console.WriteLine("Number of companies: {0}", numberOfCompanies);
```

请注意，这些方法的结果是单个标量值，而不是可枚举集合。此代码块的输出如下：

```
Number of companies: 5
```

此时，我应该提醒你一声。这些汇总方法不会区分底层集合中在你投影的字段包含重复值的行。这意味着，严格来说，前面的示例仅显示 addresses 数组中 CompanyName 字段包含值的行数。如果你想找出此表中提到了多少个不同的国家，可能会想尝试如下代码：

```
int numberOfCountries = addresses.Select(addr => addr.Country).Count();
Console.WriteLine("Number of countries: {0}", numberOfCountries);
```

输出如下：

```
Number of countries: 5
```

实际上，addresses 数组中只有三个不同的国家；只是 United States 和 United Kingdom 各出现了两次。你可以通过使用 Distinct 方法从计算中消除重复项，如下所示：

```
int numberOfCompanies =
addresses.Select(addr => addr.Country).Distinct().Count();
Console.WriteLine("Number of companies: {0}", numberOfCompanies);
```

Console.WriteLine 语句现在将输出预期结果：

```
Number of countries: 3
```

## 连接数据

就像 SQL 一样，LINQ 使你能够通过一个或多个共同键字段将多组数据连接在一起。以下示例展示了如何显示每个客户的名和姓，以及他们所在国家的名称：

```
var citiesAndCustomers = customers
    .Select(c => new { c.FirstName, c.LastName, c.CompanyName })
    .Join(addresses, custs => custs.CompanyName, addrs => addrs.CompanyName,
    (custs, addrs) => new {custs.FirstName, custs.LastName, addrs.Country });
foreach (var row in citiesAndCustomers)
{
    Console.WriteLine(row);
}
```

客户的名和姓可在 customers 数组中找到，但客户所在公司的国家存储在 addresses 数组中。customers 数组和 addresses 数组之间的共同键是公司名称。Select 方法指定 customers 数组中感兴趣的字段（FirstName 和 LastName，以及包含共同键的字段 CompanyName）。你使用 Join 方法将 Select 方法识别的数据与另一个可枚举集合连接。Join 方法的参数如下：

- 用于连接的可枚举集合
- 一个识别 Select 方法识别的数据中的共同键字段的方法
- 一个识别用于连接所选数据的共同键字段的方法
- 一个指定 Join 方法返回的可枚举结果集中所需列的方法

在此示例中，Join 方法将包含 customers 数组中 FirstName、LastName 和 CompanyName 字段的可枚举集合与 addresses 数组中的行进行连接。当客户数组中 CompanyName 字段的值与 addresses 数组中 CompanyName 字段的值匹配时，会连接这两组数据。结果集包含来自 customers 数组的 FirstName 和 LastName 字段以及来自 addresses 数组的 Country 字段的行。从 citiesAndCustomers 集合输出数据的代码显示以下信息：

```
{ FirstName = Orlando, LastName = Gee, Country = United States }
{ FirstName = Keith, LastName = Harris, Country = United States }
{ FirstName = Donna, LastName = Carreras, Country = United States }
{ FirstName = Janet, LastName = Gates, Country = Canada }
{ FirstName = Lucy, LastName = Harrington, Country = United Kingdom }
{ FirstName = David, LastName = Liu, Country = United States }
{ FirstName = Donald, LastName = Blanton, Country = United Kingdom }
{ FirstName = Jackie, LastName = Blackwell, Country = Canada }
{ FirstName = Elsa, LastName = Leavitt, Country = United Kingdom }
{ FirstName = Eric, LastName = Lang, Country = United Kingdom }
```

> **注意** 请记住，内存中的集合与关系数据库中的表不同，其中包含的数据不受相同的数据完整性约束。在关系数据库中，可以假设每个客户都有对应的公司，且每个公司都有其唯一地址。集合不强制执行相同级别的数据完整性，这意味着你很容易会有客户引用 _addresses_ 数组中不存在的公司，甚至可能在 _addresses_ 数组中出现多次相同的公司。在这些情况下，你获得的结果可能是准确的但出乎意料的。只有在充分理解要连接的数据之间的关系时，连接操作效果最好。

## 使用查询运算符

前面的部分已向你展示了许多使用 System.Linq 命名空间中定义的 Enumerable 类的扩展方法查询内存中数据的功能。该语法使用了多种高级 C# 语言特性，生成的代码有时可能很难理解和维护。为了减轻你的部分负担，C# 设计者向语言中添加了查询运算符，使你能够使用更类似 SQL 的语法来使用 LINQ 功能。

如前面本章所示的示例，你可以这样检索每个客户的名：

```
IEnumerable<string> customerFirstNames =
customers.Select(cust => cust.FirstName);
```

你可以使用 from 和 select 查询运算符重新表述此语句，如下所示：

```
var customerFirstNames = from cust in customers
select cust.FirstName;
```

在编译时，C# 编译器将此表达式解析为相应的 Select 方法。from 运算符为源集合定义别名，select 运算符指定使用此别名要检索的字段。结果是客户名的可枚举集合。如果你熟悉 SQL，请注意 from 运算符出现在 select 运算符之前。

继续沿用同样的思路，要检索每个客户的名和姓，可以使用以下语句。（你可能希望参考基于 Select 扩展方法的同一语句的前面示例。）

```
var customerNames = from cust in customers
select new { cust.FirstName, cust.LastName };
```

