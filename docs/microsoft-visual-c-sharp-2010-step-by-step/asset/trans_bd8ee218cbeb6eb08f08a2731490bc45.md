

> 注意 如果计算需要访问共享数据，则必须同步线程。这可能会带来开销，并可能抵消并行化查询的好处。

## 并行化简单集合上的 LINQ 查询

- 1. 使用 Microsoft Visual Studio 2010，打开 PLINQ 解决方案，该解决方案位于你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 28\\PLINQ 文件夹中。

- 2. 在解决方案资源管理器中，双击 Program.cs 以在代码和文本编辑器窗口中显示该文件。

这是一个控制台应用程序。应用程序的骨架结构已为你创建。Program 类包含名为 Test1 和 Test2 的两个方法，用于说明一对常见场景。Main 方法依次调用每个测试方法。

两个测试方法具有相同的一般结构；它们创建一个 LINQ 查询，运行它，并显示所用时间。每个方法的代码几乎与实际创建和运行查询的语句完全分离。你将在完成这一组练习的过程中添加这些语句。

- 3. 找到 Test1 方法。该方法创建一个大型整数数组，并用 0 到 200 之间的一组随机数填充它。随机数生成器已设置种子，因此每次运行应用程序时都应该获得相同的结果。你将添加一个 LINQ 查询，用于检索该数组中所有大于 100 的数字。

- 4. 在该方法的第一个 TODO 注释之后，添加此处以粗体显示的 LINQ 查询：

```csharp
// TO DO: Create a LINQ query that retrieves all numbers that are greater than 100
var over100 = from n in numbers
              where TestIfTrue(n > 100)
              select n;
```

单独的测试 n > 100 计算密集程度不足，无法显示并行化此查询的好处，因此代码会调用名为 TestIfTrue 的方法，该方法通过执行 SpinWait 操作稍微减慢速度。SpinWait 方法会导致处理器在短时间内不断执行特殊“无操作”指令循环，使处理器保持忙碌但不实际执行任何工作。（这称为旋转。）TestIfTrue 方法如下所示：

```csharp
public static bool TestIfTrue(bool expr)
{
    Thread.SpinWait(1000);
    return expr;
}
```

- 5. 在 Test1 方法的第二个 TODO 注释之后，添加此处以粗体显示的以下代码：

```csharp
// TODO: Run the LINQ query, and save the results in a List<int> object
List<int> numbersOver100 = new List<int>(over100);
```

请记住，LINQ 查询使用延迟执行，因此在从中检索结果之前不会运行。此语句创建一个 List<int> 对象，并使用运行 over100 查询的结果填充它。

- 6. 在 Test1 方法的第三个 TODO 注释之后，添加此处以粗体显示的以下语句：

```csharp
// TODO: Display the results
Console.WriteLine("There are {0} numbers over 100.", numbersOver100.Count);
```

- 7. 在“调试”菜单上，单击“启动但不调试”。记录运行 Test 1 所用的时间以及数组中大于 100 的项目数量。

- 8. 多次运行应用程序，并计算时间的平均值。验证大于 100 的项目数量每次都相同。完成后返回 Microsoft Visual Studio。

- 9. LINQ 查询返回的每个项目都与所有其他行独立，因此此查询非常适合分区。修改定义 LINQ 查询的语句，并为 numbers 数组指定 AsParallel 扩展方法，如此处以粗体显示：

```csharp
var over100 = from n in numbers.AsParallel()
      where n > 100
      select n;
```

- 10. 在“调试”菜单上，单击“启动但不调试”。验证 Test 1 报告的项目数量与之前相同，但执行测试所用的时间已显著减少。多次运行测试，并计算测试所需时间的平均值。如果在双核处理器（或双处理器计算机）上运行，你应该看到时间减少了 40% 到 45%。如果拥有更多处理器内核，减少幅度应更加显著。

- 11. 关闭应用程序，并返回到 Visual Studio。

前面的练习表明，通过对 LINQ 查询进行小改动，你可以获得性能提升。但是，请记住，只有当查询执行的计算需要大量 CPU 时间时，才会看到这样的结果。我通过旋转处理器稍微作弊了一下。如果没有这种开销，查询的并行版本实际上比串行版本更慢。在下一个练习中，你将看到一个在内存中连接两个数组的 LINQ 查询。这一次，练习使用更现实的数据量，因此无需人为减慢查询速度。

## 并行化连接两个集合的 LINQ 查询

- 1. 在代码和文本编辑器窗口中，找到 CustomersInMemory 类。

此类包含一个名为 Customers 的公共字符串数组。Customers 数组中的每个字符串都保存单个客户的数据，字段之间用逗号分隔；这种格式典型地代表应用程序可能从使用逗号分隔字段的文本文件中读取的数据。第一个字段包含客户 ID，第二个字段是客户所代表的公司名称，其余字段保存地址、城市、国家和邮政编码。

- 2. 找到 OrdersInMemory 类。

此类与 CustomersInMemory 类类似，但包含一个名为 Orders 的字符串数组。每个字符串中的第一个字段是订单号，第二个字段是客户 ID，第三个字段是下订单的日期。

- 3. 找到 OrderInfo 类。此类包含四个字段，用于保存订单的客户 ID、公司名称、订单 ID 和订单日期。你将使用 LINQ 查询从 Customers 和 Orders 数组中的数据填充 OrderInfo 对象的集合。

- 4. 在 Program 类中找到 Test2 方法。在此方法中，你将创建一个 LINQ 查询，该查询通过客户 ID 连接 Customers 和 Orders 数组。该查询将结果的每一行存储在 OrderInfo 对象中。

- 5. 在此方法的 try 块中，在第一个 TODO 注释之后添加此处以粗体显示的代码。

```csharp
// TO DO: Create a LINQ query that retrieves customers and orders from arrays
// Store each row returned in an OrderInfo object
var orderInfoQuery = from c in CustomersInMemory.Customers
                     join o in OrdersInMemory.Orders
                     on c.Split(',')[0] equals o.Split(',')[1]
                     select new OrderInfo
                     {
                         CustomerID = c.Split(',')[0],
                         CompanyName = c.Split(',')[1],
                         OrderID = Convert.ToInt32(o.Split(',')[0]),
                         OrderDate = Convert.ToDateTime(o.Split(',')[2], new CultureInfo("en-US"))
                     };
```

此语句定义 LINQ 查询。请注意，它使用 String 类的 Split 方法将每个字符串拆分为字符串数组。字符串按逗号字符拆分。（逗号会被删除。）一个复杂之处是，数组中的日期采用美国英语格式保存，因此将它们转换为 OrderInfo 对象中的 DateTime 对象的代码指定了美国英语格式化程序。如果你使用区域设置的默认格式化程序，日期可能无法正确解析。

- 6. 在 Test2 方法中，在第二个 TODO 语句之后添加此处以粗体显示的以下代码：

```csharp
// TODO: Run the LINQ query, and save the results in a List<OrderInfo> object
List<OrderInfo> orderInfo = new List<OrderInfo>(orderInfoQuery);
```

此语句运行查询并填充 orderInfo 集合。

- 7. 在第三个 TODO 语句之后添加此处以粗体显示的语句：

```csharp
// TODO: Display the results
Console.WriteLine("There are {0} orders", orderInfo.Count);
```

- 8. 在“调试”菜单上，单击“启动但不调试”。

验证 Test 2 检索了 830 个订单，并记录测试的持续时间。多次运行应用程序以获取平均持续时间，然后返回到 Visual Studio。

- 9. 在 Test2 方法中，修改 LINQ 查询，并将 AsParallel 扩展方法添加到 Customers 和 Orders 数组，如此处以粗体显示：

```csharp
var orderInfoQuery = from c in CustomersInMemory.Customers.AsParallel()
                     join o in OrdersInMemory.Orders.AsParallel()
                     on c.Split(',')[0] equals o.Split(',')[1]
                     select new OrderInfo
                     {
                         CustomerID = c.Split(',')[0],
                         CompanyName = c.Split(',')[1],
                         OrderID = Convert.ToInt32(o.Split(',')[0]),
                         OrderDate = Convert.ToDateTime(o.Split(',')[2], new CultureInfo("en-US"))
                     };
```

> 注意 以这种方式连接两个数据源时，它们都必须是 IEnumerable 对象或 ParallelQuery 对象。这意味着，如果为一个源指定了 AsParallel 方法，则也应为另一个源指定 AsParallel。如果未这样做，运行时不会并行化查询，你也不会获得任何好处。

- 10. 再次多次运行应用程序。请注意，Test 2 所用的时间应显著少于之前。PLINQ 可以利用多个线程来优化连接操作，通过并行获取连接每个部分的数据。

- 11. 关闭应用程序，并返回到 Visual Studio。

这两个简单的练习向你展示了 AsParallel 扩展方法和 PLINQ 的强大功能。但是，PLINQ 是一项不断发展的技术，其内部实现随着时间的推移很可能会发生变化。此外，查询中的数据量和执行的处理量也会影响使用 PLINQ 的效果。因此，你不应将这些练习视为定义你应始终遵循的固定规则。

