

ReadXml() 有一个 XmlReadMode 参数。ReadXml() 在 XmlReadMode 中有几个更多选项，如下表所示。

| VALUE | DESCRIPTION |
| :--- | :--- |
| Auto | 将 XmlReadMode 设置为最合适的设置。如果数据为 DiffGram 格式，则选择 DiffGram。如果已读取架构，或检测到内联架构，则选择 ReadSchema。如果未向 DataSet 分配架构，且未检测到内联架构，则选择 IgnoreSchema。 |
| DiffGram | 读取 DiffGram 并将更改应用到 DataSet。 |
| Fragment | 读取包含 XDR 架构片段的文档，例如 SQL Server 创建的类型。 |
| IgnoreSchema | 忽略可能找到的任何内联架构。将数据读入当前 DataSet 架构。如果数据与 DataSet 架构不匹配，则将其丢弃。 |
| InferSchema | 忽略任何内联架构。根据 XML 文档中的数据创建架构。如果 DataSet 中存在架构，则使用该架构，并在需要时扩展其他列和表。如果列存在但数据类型不同，则引发异常。 |
| ReadSchema | 读取内联架构并加载数据。不会覆盖 DataSet 中的架构，但如果内联架构中的表已存在于 DataSet 中，则会引发异常。 |

还有一个 ReadXmlSchema() 方法。它读取独立架构并创建表、列和关系。如果架构与数据不内联，则使用此方法。ReadXmlSchema() 具有相同的四个重载：带文件名和路径名的字符串、基于 Stream 的对象、基于 TextReader 的对象和基于 XmlReader 的对象。

为了显示数据表正在正确创建，我们遍历表和列并在文本框中显示名称。您可以将其与数据库进行比较，查看一切正常。最后的 foreach 循环执行此任务。图 33-6 显示输出。

![](img/70ec1e507fa16a933b9a183760a019c9_994_0.png)

FIGURE 33-6

查看列表框，您可以检查在创建的数据表中，所有列都具有正确的名称和数据类型。

另一个需要注意的是，由于前两个示例没有向数据库或从数据库传输任何数据，因此未定义 SqlDataAdapter 或 SqlConnection。这显示了 System.Xml 命名空间和 ADO.NET 的真正灵活性：您可以以多种格式查看相同的数据。如果需要进行转换并以 HTML 格式显示数据，或者需要将数据绑定到网格，则可以使用相同的数据，只需一个方法调用即可将其转换为所需格式。

## 在 XML 中序列化对象

序列化是将对象持久化到磁盘的过程。应用程序的另一部分，甚至是单独的应用程序，可以反序列化该对象，并且它将处于序列化之前的相同状态。.NET Framework 包含几种执行此操作的方法。

本节介绍 System.Xml.Serialization 命名空间，该命名空间包含用于将对象序列化为 XML 文档或流的类。这意味着对象的公共属性和公共字段将转换为 XML 元素、属性或两者兼而有之。

System.Xml.Serialization 命名空间中最重要的类是 XmlSerializer。要序列化对象，首先需要实例化一个 XmlSerializer 对象，指定要序列化的对象类型。然后需要实例化一个流/写入器对象，将文件写入流/文档。最后一步是在 XmlSerializer 上调用 Serialize() 方法，将流/写入器对象和要序列化的对象传递给它。

可序列化的数据可以是原始类型、字段、数组，以及以 XmlElement 和 XmlAttribute 对象形式嵌入的 XML。

要从 XML 文档反序列化对象，请逆转前一个示例中的过程。创建一个流/读取器和一个 XmlSerializer 对象，然后将流/读取器传递给 Deserialize() 方法。该方法返回反序列化的对象，尽管需要将其强制转换为正确的类型。

> XML 序列化程序无法转换私有数据，只能转换公共数据，并且无法序列化对象图。但是，这些不应是严重限制；通过仔细设计类，您应该能够轻松避免这些问题。如果您确实需要能够序列化公共和私有数据以及包含许多嵌套对象的对象图，则需要使用 System.Runtime.Serialization.Formatters.Binary 命名空间。

使用 System.Xml.Serialization 类可以完成的其他一些任务包括：

- 确定数据应为属性还是元素
- 指定命名空间
- 更改属性或元素名称

您的对象与 XML 文档之间的链接是用于注释类的自定义 C# 特性。这些特性用于告知序列化程序如何写出数据。随 .NET Framework 提供的 xsd.exe 工具可以帮助您创建这些特性。xsd.exe 可以执行以下操作：

- 从 XSD 架构文件生成 DataSet 类
- 生成带有 XmlSerialization 自定义特性的运行时类
- 从已开发的类生成 XSD 文件
- 限制代码中创建哪些元素
- 确定生成的代码应使用哪种编程语言（C#、Visual Basic .NET 或 JScript .NET）
- 从已编译程序集中的类型创建架构

有关 xsd.exe 命令行选项的详细信息，请参阅 Framework 文档。

尽管具有这些功能，但您不必使用 xsd.exe 来创建序列化类。该过程非常简单。以下是一个序列化类的简单应用程序。在示例开始时，您有非常简单的代码，它创建一个新的 Product 对象 pd，并用一些数据填充它：

```
private void button1_Click(object sender, EventArgs e)
{
    //new products object
    Product pd = new Product();
    //set some properties
    pd.ProductID = 1;
    pd.CategoryID = 100;
    pd.Discontinued = false;
    pd.ProductName = "Serializer Objects";
    pd.QuantityPerUnit = "6";
    pd.ReorderLevel = 1;
    pd.SupplierID = 1;
    pd.UnitPrice = 1000;
    pd.UnitsInStock = 10;
    pd.UnitsOnOrder = 0;
}
```

XmlSerializer 类的 Serialize() 方法实际执行序列化，并且它有九个重载。所需参数之一是用于写入数据的流。它可以是 Stream、TextWriter 或 XmlWriter 参数。在示例中，您创建一个基于 TextWriter 的对象 tr。接下来要做的是创建基于 XmlSerializer 的对象 sr。XmlSerializer 需要知道它正在序列化的对象的类型信息，因此您将 typeof 关键字与要序列化的类型一起使用。创建 sr 对象后，您调用 Serialize() 方法，传入 tr（基于 Stream 的对象）和要序列化的对象，在此例中为 pd。完成后，请务必关闭流：

```
//new TextWriter and XmlSerializer
TextWriter tr = new StreamWriter("serialprod.xml");
XmlSerializer sr = new XmlSerializer(typeof(Product));
//serialize object
sr.Serialize(tr, pd);
tr.Close();
webbrowser1.Navigate(AppDomain.CurrentDomain.BaseDirectory + "serialprod.xml");
```

接下来是 Product 类，即要序列化的类。它与您可能编写的任何其他类之间的唯一区别是添加了 C# 特性。特性中的 XmlRootAttribute 和 XmlElementAttribute 类继承自 System.Attribute 类。不要将这些特性与 XML 文档中的特性混淆。C# 特性只是一些声明性信息，可以在运行时由 CLR 检索（有关更多详细信息，请参见第 8 章“委托、Lambda 表达式和事件”）。在此示例中，特性描述了对象应如何序列化：

```
// class that will be serialized.
// attributes describe how object is serialized
//System.Xml.Serialization.XmlRootAttribute()]
public class Product
{
    private int prodId;
    private string prodName;
    private int catId;
    private decimal qtyPerUnit;
    private decimal unitPrice;
    private short unitsInStock;
    private short unitsOnOrder;
    private short unitsOnOrder;
    private short reorderLvl;
    private bool discontinued;
    public int Disc;

    //added the Discount attribute
    [XmlAttributeAttribute(AttributeName="Discount")]
    public int Discount
    {
        get { return disc; }
        set { disc = value; }
    }

    [XmlElementAttribute()]
    public int ProductID
    {
        get { return prodId; }
    }

    [XmlElementAttribute()]
    public string ProductName
    {
        get { return prodName; }
        set { prodName = value; }
    }

    [XmlElementAttribute()]
    public int SupplierID
    {
        get { return suppId; }
        set { suppId = value; }
    }

    [XmlElementAttribute()]
    public int CategoryID
    {
        get { return catId; }
        set { catId = value; }
    }

    [XmlElementAttribute()]
    public string QuantityPerUnit
    {
        get { return qtyPerUnit; }
        set { qtyPerUnit = value; }
    }

    [XmlElementAttribute()]
    public decimal UnitPrice
    {
        get { return unitPrice; }
        set { unitPrice = value; }
    }

    [XmlElementAttribute()]
    public short UnitsInStock
    {
        get { return unitsInStock; }
        set { unitsInStock = value; }
    }

    [XmlElementAttribute()]
    public short UnitsOnOrder
    {
        get { return unitsOnOrder; }
