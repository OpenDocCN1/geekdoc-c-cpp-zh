
你使用 where 运算符来筛选数据。以下示例演示如何从 addresses 数组中返回位于美国的公司名称：

```
var usCompanies = from a in addresses
                  where String.Equals(a.Country, "United States")
                  select a.CompanyName;
```

要对数据排序，请使用 orderby 运算符，如下所示：

```
var companyNames = from a in addresses
                   orderby a.CompanyName
                   select a.CompanyName;
```

你可以使用 group 运算符对数据进行分组：

```
var companiesGroupedByCountry = from a in addresses
                                group a by a.Country;
```

请注意，与前面演示如何分组数据的示例一样，你不提供 select 运算符，并且可以使用与前面示例完全相同的代码来遍历结果，如下所示：

```
foreach (var companiesPerCountry in companiesGroupedByCountry)
{
    Console.WriteLine("Country: {0}({1}) companies",
                      companiesPerCountry.Key, companiesPerCountry.Count());
    foreach (var companies in companiesPerCountry)
    {
        Console.WriteLine("\t{0}", companies.CompanyName);
    }
}
```

你可以在可枚举集合返回的集合上调用汇总函数（例如 Count），如下所示：

```
int numberOfCompanies = (from a in addresses
                         select a.CompanyName).Count();
```

请注意，你需要将表达式括在括号中。如果要忽略重复值，请使用 Distinct 方法，如下所示：

```
int numberOfCountries = (from a in addresses
                         select a.Country).Distinct().Count();
```

> **提示** 在许多情况下，你可能只想计算集合中的行数，而不是集合中所有行中某个字段的值的数量。在这种情况下，你可以直接在原始集合上调用 Count 方法，如下所示：
> 
> int numberOfCompanies = addresses.Count();

你可以使用 join 运算符通过共同键合并两个集合。以下示例演示了使用 join 运算符重新表述的查询，该查询返回每个集合中 CompanyName 列上的客户和地址。你使用 on 子句和 equals 运算符来指定两个集合的关联方式。（LINQ 目前仅支持等值连接）

```
var citiesAndCustomers = from c in addresses
                         join c in customers
                         on c.CompanyName equals c.CompanyName
                         select new { c.FirstName, c.LastName, a.Country };
```

注意：与 SQL 不同，LINQ 表达式中 on 子句内表达式的顺序很重要。你必须将要从中连接的项（引用 from 子句中集合的数据）放在 equals 运算符的左侧，将要与之连接的项（引用 join 子句中集合的数据）放在右侧。

LINQ 提供了大量其他方法，用于汇总信息、连接、分组和搜索数据；本节仅介绍了最常见的功能。例如，LINQ 提供了 Intersect 和 Union 方法，你可以使用它们执行集运算。它还提供 Any 和 All 等方法，你可以使用这些方法来确定集合中是否至少有一个项或所有项都匹配指定的谓词。你可以使用 Take 和 Skip 方法对可枚举集合中的值进行分区。有关详细信息，请参阅 Visual Studio 2010 随附的文档。

## 查询 Tree<TItem> 对象中的数据

本章迄今你看到的示例演示了如何查询数组中的数据。你可以对任何实现 IEnumerable 接口的集合类使用完全相同的技术。在以下练习中，你将定义一个新类来建模公司员工。你将创建一个包含 Employee 对象集合的 BinaryTree 对象，然后使用 LINQ 查询此信息。你最初将直接调用 LINQ 扩展方法，但随后将修改代码以使用查询运算符。

## 使用扩展方法从 BinaryTree 检索数据

- 1. 如果 Visual Studio 2010 未运行，请启动它。

- 2. 打开 QueryBinaryTree 解决方案，该解决方案位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 20\QueryBinaryTree 文件夹中。该项目包含 Program.cs 文件，该文件定义了 Program 类及其 Main 和 DoWork 方法（你在之前的练习中见过）。

- 3. 在解决方案资源管理器中，右键单击 QueryBinaryTree 项目，指向“添加”，然后单击“类”。在“添加新项—Query BinaryTree”对话框中，在名称框中键入 Employee.cs，然后单击“添加”。

- 4. 将此处以粗体显示的自动属性添加到 Employee 类中：

```
class Employee
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Department { get; set; }
    public int Id { get; set; }
}
```

- 5. 将此处以粗体显示的 ToString 方法添加到 Employee 类中。.NET Framework 中的类在将对象转换为字符串表示形式时使用此方法，例如使用 Console.WriteLine 语句显示对象时。

```
class Employee
{
    ...
    public override string ToString()
    {
        return String.Format("Id: {0}, Name: {1} {2}, Dept: {3}",
            this.Id, this.FirstName, this.LastName,
            this.Department);
    }
}
```

- 6. 修改 Employee.cs 文件中 Employee 类的定义以实现 IComparable<Employee> 接口，如下所示：

```
class Employee : IComparable<Employee>
{
}
```

此步骤是必需的，因为 BinaryTree 类指定其元素必须是“可比较的”。

- 7. 在类定义中右键单击 IComparable<Employee> 接口，指向“实现接口”，然后单击“显式实现接口”。

此操作将生成 CompareTo 方法的默认实现。请记住，当 BinaryTree 类需要在将元素插入树中时比较元素，会调用此方法。

- 8. 将此处以粗体显示的代码替换为 CompareTo 方法的主体。CompareTo 方法的此实现基于 Id 字段的值比较 Employee 对象。

```
int IComparable<Employee>.CompareTo(Employee other)
{
    if (other == null)
        return 1;

    if (this.Id > other.Id)
        return 1;

    if (this.Id < other.Id)
        return -1;

    return 0;
}
```

> **注意** 有关 `IComparable` 接口的说明，请参阅第 18 章“泛型简介”。

- 9. 在解决方案资源管理器中，右键单击 QueryBinaryTree 解决方案，指向“添加”，然后单击“现有项目”。在“添加现有项目”对话框中，转到你的文档文件夹中的 Microsoft Press\Visual CSharp Step By Step\Chapter 20\BinaryTree 文件夹，单击 BinaryTree 项目，然后单击“打开”。BinaryTree 项目包含你在第 19 章中实现的可枚举 BinaryTree 类的副本。

- 10. 在解决方案资源管理器中，右键单击 QueryBinaryTree 项目，然后单击“添加引用”。在“添加引用”对话框中，单击“项目”选项卡，选择 BinaryTree 项目，然后单击“确定”。

- 11. 在代码和文本编辑器窗口中显示 QueryBinaryTree 项目的 Program.cs 文件，并验证文件顶部的 using 语句列表中是否包含以下代码行：
  using System.Linq;

- 12. 将以下 using 语句添加到 Program.cs 文件顶部的列表中，以使 BinaryTree 命名空间进入作用域：
  using BinaryTree;

- 13. 在 Program 类的 DoWork 方法中，添加以下以粗体显示的语句，以构建并填充 BinaryTree 类的实例：

```
static void DoWork()
{
    Tree<Employee> empTree = new Tree<Employee>(new Employee
    { Id = 1, FirstName = "Janet", LastName = "Gates", Department = "IT" });
    empTree.Insert(new Employee
    { Id = 2, FirstName = "Orlando", LastName = "Gee", Department = "Marketing" });
    empTree.Insert(new Employee
    { Id = 3, FirstName = "Keith", LastName = "Harris", Department = "IT" });
    empTree.Insert(new Employee
    { Id = 4, FirstName = "Lucy", LastName = "Harrington", Department = "Sales" });
}
```
