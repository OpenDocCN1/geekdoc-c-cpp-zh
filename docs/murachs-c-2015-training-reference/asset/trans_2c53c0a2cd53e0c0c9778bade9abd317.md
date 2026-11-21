

## 如何连接两个或多个数据源的数据

图 23-7 显示了如何在查询中包含来自两个或多个数据源的数据。为此，您使用此图顶部显示的 join 子句。首先，此子句声明一个范围变量并命名一个数据源，就像 from 子句所做的那样。然后，它指示两个数据源之间的关系。

为了说明，此图中的示例将您在前面图中见过的 Invoice 对象列表与 Customer 对象列表连接起来。您可以在此示例开头看到 Customer 类的定义，以及声明和加载两个列表的语句。与发票列表一样，客户列表是通过调用数据库类的方法来加载的。

随后的查询表达式连接这两个列表中的数据。为此，它在 from 子句中命名发票列表，并在 join 子句中命名客户列表。然后，on 条件指示只有客户列表中客户 ID 与发票列表中客户 ID 匹配的客户才应包含在结果中。

因为发票列表和客户列表都包含在此查询表达式的数据源中，查询的其余部分可以引用任一数据源中的字段。例如，此查询表达式中的 orderby 子句按客户列表中的 Name 字段，并在该字段内按发票列表中的 InvoiceTotal 字段对结果进行排序。同样，select 子句从客户列表中选择 Name 字段，并从发票列表中选择 InvoiceTotal 字段。

此示例中的其余代码执行查询并创建一个包含客户名称和发票总额的列表。这与您在图 23-5 中看到的列表类似。但是，因为图 23-7 中的列表包含客户名称而不是客户 ID，所以它提供了更有用的信息。

虽然此图仅显示如何连接来自两个数据源的数据，但您可以扩展此语法以连接来自其他数据源的数据。例如，假设您有三个名为 invoiceList、lineItemList 和 productList 的数据源。那么，您可以使用类似以下的代码连接这些列表中的数据：

```
from invoice in invoiceList
join lineItem in lineItemList
on invoice.InvoiceID equals lineItem.InvoiceID
join product in productList
on lineItem.ProductCode equals product.ProductCode
```

连接三个表后，您可以在查询表达式中引用这些表中的任何表的字段。

## join 子句的基本语法

```
join elementName in collectionName on keyName1 equals keyName2
```

## 连接两个泛型列表数据的示例

## Customer 类

```
public class Customer
{
    public int CustomerID { get; set; }
    public string Name { get; set; }
}
```

## 获取两个数据源的代码

```
List<Invoice> invoiceList = InvoiceDB.GetInvoices();
List<Customer> customerList = CustomerDB.GetCustomers();
```

## 连接两个数据源数据的查询表达式

```
var invoices = from invoice in invoiceList
    join customer in customerList
    on invoice.CustomerID equals customer.CustomerID
    where invoice.InvoiceTotal > 150
    orderby customer.Name, invoice.InvoiceTotal descending
    select new { customer.Name, invoice.InvoiceTotal };
```

## 执行查询的代码

```
string invoiceDisplay = "Customer Name\t\tInvoice amount\n";
foreach (var invoice in invoices)
{
    invoiceDisplay += invoice.Name + "\t\t";
    invoiceDisplay += invoice.InvoiceTotal.ToString("c") + "\n";
}
MessageBox.Show(invoiceDisplay, "Joined Customer and Invoice Data");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_762_0.png)

## 描述

- join 子句允许您根据匹配的键值合并来自两个或多个数据源的数据。查询结果将仅包含满足 equals 运算符指定条件的元素。
- 您可以扩展上面显示的语法以连接来自其他数据源的数据。

## 如何使用扩展方法和 lambda 表达式

本章前面，我提到 LINQ 提供的查询运算符是作为方法实现的，您可以直接调用这些方法，而不是使用 LINQ 的 C# 子句。在接下来的主题中，您将了解这些方法的工作原理以及如何使用它们来实现 LINQ 功能。

### 扩展方法的工作原理

提供 LINQ 功能的大多数方法都是作为扩展方法实现的。扩展方法与常规方法类似，只是它定义在与其一起使用的数据类型之外。图 23-8 中的示例展示了此过程。这里，名为 FormattedPhoneNumber 的方法被实现为 String 类的扩展方法。

您应该注意实现此方法的代码有三点。首先，它是一个存储在静态类中的静态方法，这是扩展方法的要求。其次，方法第一个参数的数据类型标识该方法扩展的 .NET 类或结构。在此示例中，参数是字符串，因此该方法扩展 String 类。第三，第一个参数的声明前面带有 this 关键字。

定义扩展方法后，您可以如本图所示使用它。首先，声明一个与方法第一个参数相同类型的变量。在此示例中，声明一个字符串变量并将其赋值为电话号码的数字。然后，将扩展方法作为该字符串的方法来执行。请注意，您不向方法的第一个参数传递值。相反，执行方法的对象的值被赋给此参数。但是，如果方法定义了任何其他参数，则它们的值将如这里所示传递给方法。

### 用于实现 LINQ 功能的扩展方法

现在您了解扩展方法的工作原理，您可能想知道用于实现一些常见 LINQ C# 子句的方法是什么。这些方法在图 23-8 的表中列出。在下一个图中，您将看到如何在查询中使用其中一些方法。

## 扩展 String 数据类型的扩展方法

带有格式化电话号码的扩展方法的类

```
public static class StringExtensions
{
    public static string FormattedPhoneNumber(this string phone,
        string separator)
    {
        return phone.Substring(0, 3) + separator
            + phone.Substring(3, 3) + separator
            + phone.Substring(6, 4);
    }
}
```

### 使用扩展方法的代码

```
string phoneNumber = "5595551212";
string formattedPhoneNumber = phoneNumber.FormattedPhoneNumber(".");
MessageBox.Show(formattedPhoneNumber + "\t", "Extension Method");
```

### 生成的对话框

![](img/71238040e6ebdb807ff663de9d2d2b61_764_0.png)

## 用于实现常见 LINQ C# 子句的扩展方法

| 子句 | 方法 |
| :--- | :--- |
| where | Where |
| orderby | OrderBy, OrderByDescending, ThenBy, ThenByDescending |
| select | Select |
| join | Join |

## 描述

- 扩展方法允许从数据类型定义之外向数据类型添加方法。扩展方法必须在静态类中编码。
- 扩展方法的第一个参数标识它扩展的数据类型，并且必须前面带有 this 关键字。调用方法时，您不向此参数传递值。相反，您在由第一个参数标识的数据类型的实例上调用该方法。
- C# 使用扩展方法来实现 LINQ 提供的标准查询运算符。这些方法为 Enumerable 和 Queryable 类定义。

## lambda 表达式的工作原理

如果您读过第 13 章，您已经知道如何将 lambda 表达式与委托一起使用。但是，如果您没有读过该章节，图 23-9 总结了使用 lambda 表达式的概念。

简而言之，lambda 表达式是一个没有名称的函数，它计算表达式并返回其值。如本图所示，lambda 表达式的语法由参数列表、lambda 运算符 (=>，读作“goes to”) 和表达式组成。请注意，如果 lambda 表达式使用单个参数，可以省略括号。

要使用 lambda 表达式，您将其分配给委托类型，该类型指定方法的签名。本图中的第一个示例说明了此过程。这里，第一条语句定义一个名为 compareDel 的委托类型，它接受一个 decimal 值并返回一个 Boolean 值。然后，第二条语句声明该类型的名为 invoiceOver150 的委托，并将 lambda 表达式分配给它。在此示例中，lambda 表达式检查名为 total 的 decimal 参数是否大于 150。如果是，表达式将返回 true 值。否则，它将返回 false 值。

在此示例中，lambda 表达式被分配给一个变量。然后，在执行 lambda 表达式的代码中，该变量用于引用 lambda 表达式并传入 decimal 值。但是，在将 lambda 表达式与 LINQ 一起使用时，您将像接下来看到的那样将它们内联编码。

## 如何将 lambda 表达式与扩展方法一起使用

几个用于实现 LINQ 的扩展方法定义一个或多个接受 lambda 表达式的参数。就像您在上一个示例中看到的 invoiceOver150 变量一样，这些参数代表指定方法签名的委托。例如，Where 方法的第二个参数定义为接受具有两个参数的函数的委托。第一个参数是源元素，第二个参数是 Boolean 表达式。

图 23-9 中的第二个示例应该帮助您理解此过程。这里，查询使用扩展方法和 lambda 表达式，而不是 C# 子句。在审查此查询时，请记住，使用扩展方法时，您在其扩展的数据类型的实例上执行它。在此示例中，扩展方法在 invoiceList 对象上执行，该对象是 Enumerable 类型。

此处显示的查询使用四个扩展方法，每个方法都接受一个标识两个参数的 lambda 表达式。在每种情况下，第一个参数是源元素，在此示例中是发票。然后，Where 方法的 lambda 表达式的第二个参数是 Boolean 表达式，OrderBy 和 ThenByDescending 方法的第二个参数是指定用于排序的字段的表达式，Select 方法的第二个参数是标识查询将返回的值的对象。

