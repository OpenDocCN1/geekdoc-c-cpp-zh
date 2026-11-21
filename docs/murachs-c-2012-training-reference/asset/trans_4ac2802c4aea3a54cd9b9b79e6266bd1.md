

## from 子句的语法

```csharp
from [type] elementName in collectionName
```

## 使用 decimal 数组的示例

获取数据源的语句

```csharp
decimal[] salesTotals =
    new decimal[4] {1286.45m, 2433.49m, 2893.85m, 2094.53m};
```

定义查询表达式的语句

```csharp
var salesList = from sales in salesTotals
                select sales;
```

执行查询的代码

```csharp
decimal sum = 0;
foreach (var sales in salesList)
    sum += sales;
```

## 使用发票泛型列表作为数据源的示例

Invoice 类

```csharp
public class Invoice
{
    public int InvoiceID { get; set; }
    public int CustomerID { get; set; }
    public DateTime InvoiceDate { get; set; }
    public decimal ProductTotal { get; set; }
    public decimal SalesTax { get; set; }
    public decimal Shipping { get; set; }
    public decimal InvoiceTotal { get; set; }
}
```

获取数据源的语句

```csharp
List<Invoice> invoiceList = InvoiceDB.GetInvoices();
```

定义查询表达式的语句

```csharp
var invoices = from invoice in invoiceList
               select invoice;
```

执行查询的代码

```csharp
decimal sum = 0;
foreach (var invoice in invoices)
    sum += invoice.InvoiceTotal;
```

## 描述

- from 子句标识查询的数据源，并声明一个范围变量，用于表示数据源中的每个元素。
- 如果查询表达式中使用的范围变量和执行查询的 foreach 语句中使用的迭代变量引用相同类型的元素，则应为它们指定相同的名称以保持清晰。否则，应为它们指定不同的名称，以指示它们引用的元素类型。
- from 子句必须是查询表达式中的第一个子句。此外，查询表达式必须以 select 子句或 group 子句结束。

图 23-3 如何标识查询的数据源

为这些变量使用相同的名称。事实上，当你编写更复杂的查询表达式时，你会希望使用不同的变量名称来指示它们引用的元素之间的差异。当你在本章后面看到 select 子句时，这会更有意义。

## 如何筛选查询结果

要筛选查询结果，请使用图 23-4 中所示的 where 子句。在此子句中，你指定元素必须满足的条件，以便由查询返回。该条件编码为布尔表达式，类似于你在第 5 章中学习的表达式。本图中的两个示例说明了此工作原理。

第一个示例中的 where 子句指定，要从 salesTotals 数组中返回元素，其值必须大于 2000。请注意，此处由 from 子句声明的范围变量在 where 子句中用于引用查询返回的元素。然后，执行查询的代码将返回的值添加到字符串中，然后在消息框中显示该字符串。如果将此消息框中列出的值与图 23-3 中显示的数组中的值进行比较，你会发现小于 2000 的值已被省略。

第二个示例类似，但它使用发票的泛型列表。在此处，where 子句指示只有发票总额大于 150 的发票才应由查询返回。请再次注意，由 from 子句声明的范围变量用于引用查询返回的元素。不过，这一次，由于每个元素都是 Invoice 对象，where 子句上的条件可以引用该对象的成员。

## where 子句的语法

```
where condition
```

## 筛选 salesTotals 数组的示例

仅返回大于 $2000 的销售额的查询表达式

```csharp
var salesList = from sales in salesTotals
where sales > 2000
select sales;
```

## 执行查询的代码

```csharp
string salesDisplay = "";
foreach (var sales in salesList)
    salesDisplay += sales.ToString("c") + "\t\t\n";
MessageBox.Show(salesDisplay, "Sales Over $2000");
```

![](img/02fb839fef7d0d6dbcc9389ed7c298da_734_0.png)

## 筛选发票泛型列表的示例

返回总额超过 $150 的发票的查询表达式

```csharp
var invoices = from invoice in invoiceList
where invoice.InvoiceTotal > 150
select invoice;
```

## 执行查询的代码

```csharp
string invoiceDisplay = "";
foreach (var invoice in invoices)
    invoiceDisplay += invoice.InvoiceTotal.ToString("c") + "\t\t\n";
MessageBox.Show(invoiceDisplay, "Invoices Over $150");
```

![](img/02fb839fef7d0d6dbcc9389ed7c298da_734_1.png)

## 描述

- where 子句允许你通过指定数据源中的元素必须满足的条件来筛选数据源中的数据，以便由查询返回。
- 该条件编码为布尔表达式，可以包含一个或多个关系运算符和逻辑运算符。

## 如何对查询结果进行排序

如果你希望查询结果按特定顺序返回，可以在查询表达式中包含 orderby 子句。该子句的语法如图 23-5 顶部所示。此语法指示你可以按一个或多个表达式进行升序或降序排序。

要了解此工作原理，本图中的第一个示例展示了如何对 salesTotals 数组进行排序。在此处，查询表达式包含一个 orderby 子句，该子句按升序（默认）对数组中的元素进行排序。为此，它命名了由 from 子句声明的范围变量。如果将此查询的结果与前一图中显示的结果进行比较，你会看到顺序是如何变化的。

第二个示例展示了如何按两个表达式对查询结果进行排序。在此情况下，查询将按客户 ID 顺序中的降序发票总额返回泛型发票列表中的发票。如果查看此查询的结果，你可以看到客户 ID 处于升序。你还可以看到，第二和第三张发票属于同一客户，且总额最大的发票列在第一位。

## orderby 子句的语法

```
orderby expression1 [ascending|descending]
[, expression2 [ascending|descending]]...
```

## 对 salesTotals 数组进行排序的示例

按升序对销售额进行排序的查询表达式

```csharp
var salesList = from sales in salesTotals
 where sales > 2000
 orderby sales
 select sales;
```

## 执行查询的代码

```csharp
string salesDisplay = "";
foreach (var sales in salesList)
 salesDisplay += sales.ToString("c") + "\t\t\n";
MessageBox.Show(salesDisplay, "Sorted Sales Over $2000");
```

![](img/02fb839fef7d0d6dbcc9389ed7c298da_736_0.png)

## 对发票泛型列表进行排序的示例

按客户 ID 和发票总额对发票进行排序的查询表达式

```csharp
var invoices = from invoice in invoiceList
 where invoice.InvoiceTotal > 150
 orderby invoice.CustomerID, invoice.InvoiceTotal descending
 select invoice;
```

## 执行查询的代码

```csharp
string invoiceDisplay = "Cust ID\tInvoice amount\n";
foreach (var invoice in invoices)
 invoiceDisplay += invoice.CustomerID + "\t" +
 + invoice.InvoiceTotal.ToString("c") + "\n";
MessageBox.Show(invoiceDisplay, "Sorted Invoices Over $150");
```

![](img/02fb839fef7d0d6dbcc9389ed7c298da_736_1.png)

## 描述

- orderby 子句允许你指定查询结果的排序方式。你可以在此子句中指定一个或多个表达式。

## 如何从查询中选择字段

迄今为止，你在本章中看到的查询都返回了数据源的完整元素。为此，select 子句只是命名了表示这些元素的范围变量。但你也可以返回元素的选定字段。为此，你按图 23-6 所示编码 select 子句。如你所见，select 子句允许你识别要包含在查询结果中的一个或多个字段。返回非完整源元素内容的查询称为投影。

为了说明此工作原理，本图中的第一个示例使用名为 employeeSales 的排序列表。该列表的键是员工姓名，值是销售总额。你可以在此示例开头看到该列表的定义及其包含的数据。

使用此列表的查询表达式包含 from、where 和 orderby 子句。where 子句指示只有值（销售总额）大于 2000 的元素才应返回，orderby 子句指示返回的元素应按值的降序排序。此外，此查询表达式包含一个 select 子句，指示只应返回键字段（员工姓名）。

执行此查询的 foreach 语句的工作方式与你在本章中看到的其他语句类似。它创建一个包含员工姓名列表的字符串。但是，请注意，此语句中使用的迭代变量的名称与查询表达式中使用的范围变量的名称不同。这是因为查询表达式中的变量引用排序列表中的元素，而 foreach 语句中的变量仅引用查询从列表中返回的员工姓名。

第二个示例展示了一个查询表达式，该表达式从 Invoice 对象中返回选定字段。具体来说，它返回 CustomerID 和 InvoiceTotal 字段。如果回顾前一图中的示例，你会发现执行查询时只使用了这两个字段。因此，只需要检索这两个字段。

请注意，此示例中的 select 子句使用对象初始化器来创建查询返回的对象。在此情况下，每个对象包括 CustomerID 属性和 InvoiceTotal 属性。但是，与你在第 12 章中看到的对象初始化器不同，此处显示的对象初始化器不指定类型。这是因为仅包含 CustomerID 和 InvoiceTotal 属性的类型不存在。在这种情况下，会创建匿名类型。请注意，由于匿名类型的名称由编译器生成，你无法直接引用它。在大多数情况下，这不是问题。如果是问题，你可以定义要使用的类型，然后在对象初始化器上为其命名。

除了类型之外，对象初始化器中还省略了属性名称。因此，属性被赋予与初始化器中列出的字段相同的名称。如果这不是你想要的，你可以在初始化器中指定名称。例如，如果我想将此处所示类型的两个属性命名为 ID 和 Total，我可以这样编码初始化器：

```csharp
new { ID = invoice.CustomerID, Total = invoice.InvoiceTotal }
```

