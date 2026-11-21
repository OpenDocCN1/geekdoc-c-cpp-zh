
创建一个详细信息不完整的新发票。在这种情况下，你的代码可能会编写为抛出类型为 InvalidInvoiceException 的自定义异常。然后你可以这样装饰你的测试方法。

单击此处查看代码图像

```
[TestMethod()]
[ExpectedException(typeof(InvalidInvoiceException),
"The Invalid Invoice Exception was not thrown.")]
public void Invoice_Is_Valid() {
    //create a bad, new invoice instance to test against
}
```

请注意，在此代码中，如果未抛出异常，则会提供一条错误消息作为测试结果（The Invalid Invoice Exception was not thrown）。此错误消息是 ExpectedException 特性的可选参数。

你可以将断言与 ExpectedException 特性结合使用。在这种情况下，断言都需要通过，并且必须抛出异常，测试方法才被视为通过。

> **注意**
> 
> 生成的异常必须与预期异常的类型相同。例如，生成的异常不能继承自预期异常。在这种情况下，测试被视为失败。

## 创建数据驱动的单元测试

让我们在基本单元测试概念和单元测试框架特性类的知识基础上，探讨如何创建一个从数据源获取数据的单元测试。

回顾清单 8.1，你记得我们曾在测试的“安排”部分手动定义几个发票对象。对于我们在此处处理的有限数据来说，这没问题，但如果我们想要或需要更大的数据集，这很快就会变得难以管理。换句话说，与其只测试添加两个发票行的场景，如果我们想添加数百行怎么办？如果我们想动态填充这些行项目，而不是在测试方法中硬编码它们，又该怎么办？在这些情况下，你希望以这样的方式编写单元测试，使其从实际数据源获取其值。

编写单元测试的基本流程保持不变，只需做以下调整：

- 创建将用于向单元测试注入值的数据源。
- 向单元测试类添加 TestContext 属性（公共）。
- 从单元测试项目添加对 System.Data 的引用。
- 向方法添加 DataSource 特性，以将数据连接到单元测试方法。

让我们通过添加另一个单元测试方法，将数据驱动场景付诸实践。这个测试用于验证 InvoiceLineItem 对象是否成功生成行项目总计（即每行的价格与数量的乘积）。测试将针对通过数据源添加到发票的每个行项目执行一次。

### 添加数据源

任何可通过 .NET 访问的数据源都可以：SQL Server 中的表、对象集合、Excel 文件、CSV 文件等等。由于实现起来快速简便，让我们将发票测试数据存储在 CSV 文件中。

首先，我们向测试项目添加一个文本文件（右键单击项目，选择“添加新项”，然后选择文本文件项模板）；我们将文件命名为 InvoiceTestData.csv。

接下来，我们输入以下值并保存文件。文件中的每一行代表一个发票行项目。字段由逗号分隔，例如名称、描述、数量和价格。请记住，你可以从此书关联的网站下载本章的代码：informit.com/title/9780672337369。

```
"Prod 1","line 1",2,2.50
"Prod 2","line 2",0,100
"Prod 3","line 3",10,1.25
"Prod 4","line 4",3,3.33
"Prod 5","line 5",1000,10
"Prod 6","line 6",2,5
"Prod 7","line 7",1,9.10
"Prod 8","line 8",5,5
"Prod 9","line 9",8,9.75
"Prod 10","line 10",20,2000
```

由于我们选择使用文件来存储测试数据，我们希望确保该文件作为任何生成的一部分与单元测试二进制文件一起部署。CSV 文件需要标记为内容，并且其生成操作需要设置为“始终复制”或“如果较新则复制”。为此，在“解决方案资源管理器”窗口中右键单击该文件，并使用属性窗口将“生成操作”和“复制到输出目录”的值更改为上述值。

文件设置完成后，让我们编写数据源特性。DataSource 特性类有三个重载。第一个只接受一个参数：dataSource=SettingName。在这种情况下，你需要传递在配置文件中定义的数据源设置名称。第二个重载同时接受 connectionString 和 tableName。在这种情况下，你向 DataSource 传递一个有效的连接字符串，并指示你打算绑定到单元测试的表名称。最后一个重载接受 providerInvariantName、connectionString、tableName 和 dataAccessMethod。提供程序名称用于指示提供程序的类型，例如 CSV 提供程序、SQL Server 或类似项。连接字符串基于你选择的提供程序，并指示如何访问数据。表名称是包含你数据的表（或文件）的名称。最后，数据访问方法确定你的数据如何绑定到单元测试：按顺序或随机。

以下是针对我们 CSV 文件的示例。

单击此处查看代码图像

```
[DataSource ("Microsoft.VisualStudio.TestTools.DataSource",
"InvoiceTestData.csv", "InvoiceTestData#csv",
DataAccessMethod.Sequential)]
```

### 注意

第一个参数使用的是单元测试框架中内置的 CSV 数据源解析器。对于其他数据源（例如 SQL 表甚至 Excel 文件），配置此数据源的方式会有所不同。你应查阅 Microsoft 开发人员网络 (MSDN) 文档，以确定如何为你的数据源准确构建此特性。

请注意，在前面的代码示例中，DataSource 特性构造函数的第一个参数定义了 CSV 提供程序。下一个参数是指向实际数据文件的连接字符串。第三个参数 (InvoiceTestData#csv) 仅表示表名不存在，而是文件名。最后一个参数（枚举 DataAccessMethod.Sequential）表示每行应按顺序绑定到单元测试。

由于此处我们正在部署一个文件作为数据源，因此还需要一个额外的特性 DeploymentItem，以告知单元测试框架应查找哪个特定的部署文件。这样，这个测试方法就有三个特性，如下所示。

单击此处查看代码图像

```
[TestMethod]
[DataSource ("Microsoft.VisualStudio.TestTools.DataSource",
"InvoiceTestData.csv", "InvoiceTestData#csv",
DataAccessMethod.Sequential)]
[DeploymentItem ("InvoiceTestData.csv") ]
```

特性就位后，我们可以编写测试方法。请参阅清单 8.2 了解最终成品。我们的数据源中的每一行都通过我们添加到单元测试类的 TestContext 属性来访问。由于我们正确地为方法添加了特性，它将针对数据源中的每一行调用一次。

我们在“安排”部分从行中提取值（项目编号、描述、数量和价格），然后使用这些值创建一个新的 InvoiceLineItem 对象。在“执行”部分，我们创建 LineItem 实例并保存其生成的行项目总计。最后，在“断言”部分，我们将 LineItem 对象中的总计与我们手动计算的总计进行比较。如果它们相等，则我们的代码已通过单元测试。请注意，你也可以将预期值直接放入测试数据中。

**清单 8.2 使用 CSV 文件驱动单元测试**

单击此处查看代码图像

```
[TestMethod]
[DataSource ("Microsoft.VisualStudio.TestTools.DataSource",
"InvoiceTestData.csv", "InvoiceTestData#csv",
DataAccessMethod.Sequential)]
[DeploymentItem("InvoiceTestData.csv")]
public void ComputeLineItemsTest()
{
    //arrange --------------------------------------
    string name =
    Convert.ToString(TestContext.DataRow[0]);
    string desc =
    Convert.ToString(TestContext.DataRow[1]);
    short qty =
    Convert.ToInt16(TestContext.DataRow[2]);
    double price =
    Convert.ToDouble(TestContext.DataRow[3]);

    double expected = qty * price;

    //act
    InvoiceLineItem line = new InvoiceLineItem(name,
    price, desc, qty);
    double actual = line.Total;

    //assert ---------------------------------------
    Assert.AreEqual(expected, actual, "Line total is incorrect.");
}
```

图 8.9 显示了新创建的单元测试结果。请注意，数据驱动的单元测试将针对数据源 CSV 文件中的每一行执行一次。
