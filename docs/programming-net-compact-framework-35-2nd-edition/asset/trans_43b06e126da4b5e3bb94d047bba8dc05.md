

classes. LINQ不关心集合类属于哪个类别。然而，它确实需要该类已实现IEnumerable接口。如果类已实现IEnumerable，LINQ（如同foreach一样）可以处理该类的对象。如果类还实现了IList，LINQ可能能够为某些运算符提供性能优化。但LINQ的功能方面取决于目标类是否已实现IEnumerable，无论该类是ADO.NET DataTable、List<Employee>，还是您自己设计的类。

最常用的通用集合类，即System.Array类和System.Collections.Generic类，提供了您在编写LINQ表达式时经常会用到的以下功能。

- 集合中的项可以限制为某个特定类的对象。因此，我们可以说“字符串数组”或“客户列表”，并确信我们的数组只包含字符串，我们的列表只包含客户。
- 如前所述，集合类必须实现IEnumerable，因此集合中的项可以被枚举。也就是说，它们可以逐个访问。我们通常通过使用foreach语句来利用枚举。即使是不提供索引的集合类（如Queue和Stack），也通过IEnumerable接口提供枚举，从而提供foreach功能。
- 集合可以确定某个对象是否在集合中。测试方法可能名为Contains，也可能名为Exists，但总是有方法可以进行测试。

在编写LINQ代码时，您将看到这些常见功能在我们将要使用的各种LINQ函数中体现出来。

### 7.1.2 Compact Framework中的LINQ

在.NET 3.5中，LINQ有五个主要变体：LINQ to SQL、LINQ to Entities、LINQ to Dataset、LINQ to Objects和LINQ to XML。前两个（LINQ to SQL和LINQ to Entities）主要用于访问关系数据库，在Compact Framework中不可用。这就是我们之前说明的原因：在Compact Framework中，LINQ不仅仅是简化关系数据库访问的工具，而是集合操作器。由于LINQ to SQL和LINQ to Entities在Compact Framework中不可用，我们将把精力集中在其他LINQ变体上，特别是LINQ to Datasets和LINQ to Objects。

但在分别讨论每个变体之前，我们应该先对LINQ语法做一些总体评论。在这些介绍性评论中，我们将以广义的方式使用“collections”一词，这个词既包括集合也包括数组，绝不将我们的评论仅限于System.Collections.Generic命名空间的成员。

如前所述，LINQ方法是IEnumerable类的泛型方法，这意味着它们作用于对象集合，就像SQL子句作用于RDBMS的终极集合（即表的行）一样。与SQL语句类似，LINQ方法可以返回一个新的对象集合，也可以返回一个单个值。在清单7.1的代码中，Where、OrderBy和Select各自返回了一个新集合；该集合随后由紧随其后的方法进一步细化。总共调用了四个LINQ方法，将原始的employee.Orders集合转换为绑定到ComboBox的列表。

在定义由LINQ运算符（如Where）返回的集合时，=>符号意味着=>前面的单词是一个占位符变量。对于原始集合中的每个对象，对该对象的引用将被放入占位符变量中，=>符号右侧的代码将被执行，结果将用于构建新集合或计算一个值。因此，无论是

```
mylist.Where(order => order.CustomerID == "BERGS").Select();
and our old friend foreach, as in
foreach (Order order in employee.Orders)
{
    if (order.CustomerID == "BERGS")
    {
        // Add this order to an existing collection.
    }
}
```

通过order占位符变量访问employee.Orders集合中的每个订单，并使用它来生成新集合。

=>符号有多种称呼；在正式的LINQ术语中，它是lambda表达式运算符；在C#规范中，它是匿名函数；在常用语中，它是“goes to”变量。

占位符变量的名称由您决定。在本章开头展示的复杂示例中，我们在三个方法中分别使用了不同的名称。我们分别选择了order、active和sorted，以反映正在完成的进展。更常见的是，开发人员会在每个方法中使用相同的名称。

### 7.1.3 延迟执行

使LINQ独特的另一个方面是，构成完整转换的并非所有方法调用都需要在单个语句中声明。因此，总的LINQ操作定义可以分解为多个单独的声明，这些声明将作为单个操作执行。例如，前面显示的语句，

```
myList.Where(order => order.CustomerID == "BERGS").Select();
```

可以拆分为以下内容：

```
var bergsCriteria =
    myList.Where(order => order.CustomerID == "BERGS"):
:
:
List<Order> bergsOrders =
    new List<Order>(bergsCriteria.Select(order => order));
```

第一个语句定义了Berg订单的条件。第二个语句选择所有符合条件的订单，并用它们来构建一个仅包含Berg订单的新列表。请注意，第一个方法不会在声明它的行上执行。其执行被延迟，成为第二个语句执行的一部分。因此，出现在bergsOrders中的订单是执行第二个语句时满足第一个语句中指定条件的订单。也就是说，在遇到第一个语句时存在于myList中的订单并不决定bergsOrders的内容；决定bergsOrders内容的是在遇到第二个语句时存在于myList中的订单。

还要注意，bergsCriteria是一个变量；其内容可以在运行时修改。程序可以将where方法条件放入bergsCriteria，执行第二个语句，将不同的where方法条件放入bergsCriteria，再次执行第二个语句，并生成完全不同的订单集合。将本质上是源代码的内容存储在变量中以供后续执行的能力非常有用。

可以跨多行代码定义的查询称为可组合的。查询定义会在某个时间点变得不可更改，无法再进行修改。一旦像Select这样遍历集合的LINQ运算符执行后，就无法再进行组合了。

有了这些背景知识，我们就可以讨论编码示例，并将注意力转向我们的示例应用程序，我们使用该应用程序来演示LINQ to Datasets和LINQ to Objects。该应用程序有三个版本：一个使用数据集，一个使用业务对象，还有一个结合了两者的优点且所需代码最少。

## 7.2 示例应用程序

我们的示例应用程序将是一个订单录入应用程序。我们选择订单录入应用程序作为本章的示例，主要有两个原因。第一是使其成为一个非平凡的、面向业务的应用程序，以展示LINQ操作ADO.NET数据对象和业务对象的能力，从而轻松执行常见任务。

将其设为订单录入应用程序的第二个原因是，一个熟悉的数据源已经可用：Northwind数据库。Northwind数据库已经存在很长时间了，其结构对许多人来说都很熟悉，以至于我们在之前的示例中已经使用过它。重要的是，我们的应用程序是否是订单录入应用程序，不如它是否说明了在您的应用程序中使用LINQ的方法以及这样做的好处。

我们的应用程序将使用五个Northwind表，如表7.1所示。为了消除大量代码和文本的重复，我们将从每个表中使用少量列，仅足以说明典型智能设备应用程序需要执行的操作，并将使用LINQ尽可能多地完成这些操作。

