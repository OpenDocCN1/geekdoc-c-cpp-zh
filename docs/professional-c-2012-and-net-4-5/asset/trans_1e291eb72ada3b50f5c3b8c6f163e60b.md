

```xml
<?xml version="1.0" encoding="utf-8"?>
<Inventory xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
<Product Discount="0.0">
<ProductID>100</ProductID>
<ProductName>Product Things</ProductName>
<SupplierID>0</SupplierID>
<CategoryID>0</CategoryID>
<UnitPrice>0</UnitPrice>
<UnitsInStock>0</UnitsInStock>
<UnitsOnOrder>0</UnitsOnOrder>
<ReorderLevel>0</ReorderLevel>
<Discontinued>false</Discontinued>
</Product>
<Book Discount="0.0">
<ProductID>101</ProductID>
<ProductName>Use Your New Product Things</ProductName>
<SupplierID>0</SupplierID>
<CategoryID>0</CategoryID>
<UnitPrice>0</UnitPrice>
<UnitsInStock>0</UnitsInStock>
<UnitsOnOrder>0</UnitsOnOrder>
<ReorderLevel>0</ReorderLevel>
<Discontinued>false</Discontinued>
<ISBN>123456789</ISBN>
</Book>
</Inventory>
```

```csharp
private void button2_Click(object sender, System.EventArgs e)
{
    Inventory newInv;
    FileStream fsNew = new FileStream("order.xml", FileMode.Open);
    XmlSerializer newSr = new XmlSerializer(typeof(Inventory));
    newInv = (Inventory)newSr.Deserialize(fsNew);
    foreach(Product prod in newInv.InventoryItems)
        listBox1.Items.Add(prod.ProductName);
    fsNew.Close();
}
```

## 在没有源代码访问权限的情况下进行序列化

好吧，这一切都很棒，但如果你无法访问正在被序列化的类型的源代码怎么办？如果你没有源代码，就无法添加特性。还有另一种方法：你可以使用 XmlAttributes 类和 XmlAttributeOverrides 类。这两个类共同使你能够完成与刚才完全相同的操作，但无需添加特性。本节演示了此过程的工作原理。

对于本示例，请想象 Inventory、Product 和派生的 BookProduct 类位于单独的 DLL 中，并且你没有源代码。Product 和 BookProduct 类与前面的示例相同，但请注意，现在 Inventory 类中未添加任何特性：

```csharp
public class Inventory
{
    private Product[] stuff;
    public Inventory() {}
    public Product[] InventoryItems
    {
        get { return stuff; }
        set { stuff = value; }
    }
}
```

接下来，你在 button1_Click 事件处理程序中处理序列化：

```csharp
private void button1_Click(object sender, System.EventArgs e)
{

```

序列化过程的第一步是为要重写的每个数据类型创建一个 XmlAttributes 对象和一个 XmlElementAttribute 对象：

```csharp
XmlAttributes attrs=new XmlAttributes();
attrs.XmlElements.Add(new XmlElementAttribute("Book", typeof(BookProduct)));
attrs.XmlElements.Add(new XmlElementAttribute("Product", typeof(Product)));
```

这里可以看到，你正在将新的 XmlElementAttribute 对象添加到 XmlAttributes 类的 XmlElements 集合中。XmlAttributes 类具有与可应用的特性对应的属性；在前面的示例中你查看过的 XmlArray 和 XmlArrayItems 只是其中几个。你现在有一个 XmlAttributes 对象，其中两个基于 XmlElementAttribute 的对象已添加到 XmlElements 集合中。

现在你创建一个 XmlAttributeOverrides 对象：

```csharp
XmlAttributeOverrides attrOver=new XmlAttributeOverrides();
attrOver.Add(typeof(Inventory), "InventoryItems", attrs);
```

此类的 Add 方法有两个重载。第一个重载接受要重写的对象的类型信息和你之前创建的 XmlAttributes 对象。另一个重载（即你正在使用的那个）还接受一个字符串值，即重写对象中的成员。在此示例中，你想要重写 Inventory 类中的 InventoryItems 成员。

创建 XmlSerializer 对象时，你将 XmlAttributeOverrides 对象作为参数添加。现在 XmlSerializer 知道你想要重写哪些类型以及需要为这些类型返回什么：

```csharp
//create the Product and Book objects
Product newProd=new Product();
BookProduct newBook=new BookProduct();
newProd.ProductID=100;
newProd.ProductName="Product Thing";
newProd.ProductID=101;
newBook.ProductName="How to Use Your New Product Thing";
newBook.SupplierID=10;
newBook.ISBN="123456789";
Product[] inventory=new Product[] { newProd,newBook };
Inventory inv=new Inventory();
inv.InventoryItems=inventory;
TextWriter tr=new StreamWriter("c:\\inventory.xml");
XmlSerializer ser=new XmlSerializer(typeof(Inventory), attrOver);
ser.Serialize(tr, inv);
tr.Close();
}
```

如果执行 Serialize 方法，你将获得以下 XML 输出：

```xml
<?xml version="1.0" encoding="utf-8"?>
<Inventory xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Product Discount="0">
    <ProductID>100</ProductID>
    <ProductName>Product Things</ProductName>
    <SupplierID>0</SupplierID>
    <CategoryID>0</CategoryID>
    <Quantity>0</Quantity>
    <UnitPrice>0</UnitPrice>
    <UnitsInStock>0</UnitsInStock>
    <UnitsOnOrder>0</UnitsOnOrder>
    <ReorderLevel>0</ReorderLevel>
    <Discontinued>false</Discontinued>
  </Product>
  <Book Discount="0">
    <ProductID>101</ProductID>
    <ProductName>Use Your New Product Things</ProductName>
    <SupplierID>0</SupplierID>
    <CategoryID>0</CategoryID>
    <Quantity>0</Quantity>
    <UnitPrice>0</UnitPrice>
    <UnitsInStock>0</UnitsInStock>
    <UnitsOnOrder>0</UnitsOnOrder>
    <ReorderLevel>0</ReorderLevel>
    <Discontinued>false</Discontinued>
    <ISBN>123456789</ISBN>
  </Book>
</Inventory>
```

如你所见，你得到的 XML 与前面的示例相同。要反序列化此对象并重新创建你最初使用的基于 Inventory 的对象，你需要创建与序列化对象时相同的所有 XmlAttributes、XmlElementAttribute 和 XmlAttributeOverrides 对象。完成此操作后，你可以读取 XML 并重新创建 Inventory 对象，就像之前一样。以下是反序列化 Inventory 对象的代码：

```csharp
private void button2_Click(object sender, System.EventArgs e)
{
    //create the new XmlAttributes collection
    XmlAttributes attrrs=new XmlAttributes();
    //add the type information to the elements collection
    attrrs.XmlElements.Add(new XmlElementAttribute("Book", typeof(Product)));
    attrrs.XmlElements.Add(new XmlElementAttribute("Product", typeof(Product)));
    XmlAttributeOverrides attrOver=new XmlAttributeOverrides();
    //add to the Attributes collection
    attrOver.Add(typeof(Inventory), "InventoryItems", attrrs);
    //need a new Inventory object to deserialize to
    Inventory newInv;
    //deserialize and load data into the listbox from deserialized object
    FileStream f=new FileStream(@"\\..\\inventory.xml", FileMode.Open);
    XmlSerializer newSr=new XmlSerializer(typeof(Inventory), attrOver);
    newInv=(Inventory)newSr.Deserialize(f);
    if(newInv!=null)
    {
        foreach(Product prod in newInv.InventoryItems)
        {
            listBox1.Items.Add(prod.ProductName);
        }
    }
    f.Close();
}
```

请注意，前几行代码与你用于序列化对象的代码相同。

System.Xml.XmlSerialization 命名空间提供了一组非常强大的工具，用于将对象序列化为 XML。通过将对象序列化和反序列化为 XML 而不是二进制格式，你可以对该 XML 进行其他操作，大大增加了设计的灵活性。

## LINQ to XML 和 .NET

随着 LINQ 引入 .NET Framework，重点放在了轻松访问应用程序中要使用的数据上。XML 是应用程序空间中主要的数据存储之一，因此创建 LINQ to XML 实现是自然而然的演进。

在 LINQ to XML 发布之前，使用 System.Xml 处理 XML 并非易事。随着 System.Xml.Linq 的加入，你现在拥有一组功能，使在代码中处理 XML 的过程变得容易得多。

许多开发者以前倾向于使用 XmlDocument 对象在应用程序代码中创建 XML。该对象使你能够创建 XML 文档，以分层方式追加元素、特性和其他项目。借助 LINQ to XML 和 System.Xml.Linq 命名空间的加入，你拥有的工具使创建 XML 文档的过程变得简单得多。

### 使用不同的 XML 对象

除了 .NET 4.5 中包含的 LINQ 查询功能之外，.NET Framework 还包括一些 XML 对象，它们工作良好到足以在 LINQ 之外独立使用。你可以使用这些对象来代替直接使用 DOM。System.Xml.Linq 命名空间包括一系列 LINQ to XML 辅助对象，使在内存中处理 XML 文档变得容易得多。

以下各节描述了此命名空间中可用的对象。

> 注意 本章中的许多示例使用一个名为 Hamlet.xml 的文件，你可以在 http://metalab.unc.edu/bosak/xml/eg/shaks200.zip 处找到它。它包含莎士比亚的所有剧本，以 XML 文件形式存储。

### XDocument

XDocument 是 pre-.NET 3.5 世界中 XmlDocument 对象的替代品；在处理 XML 文档时，它更易于使用。XDocument 对象与此空间中的其他新对象协同工作，例如 XNamespace、XComment、XElement 和 XAttribute 对象。

XDocument 对象的更重要成员之一是 Load 方法：

```csharp
XDocument xdoc = XDocument.Load(@"C:\Hamlet.xml");
```

此操作将 Hamlet.xml 的内容加载为内存中的 XDocument 对象。你也可以将 TextReader 或 XmlReader 对象传递给 Load 方法。从此处，你可以以编程方式处理 XML（代码文件 ConsoleApplication1.sln）：

```csharp
XDocument xdoc = XDocument.Load(@"C:\Hamlet.xml");
Console.WriteLine(xdoc.Root.Name.ToString());
Console.WriteLine(xdoc.Root.HasAttributes.ToString());
```

这将产生以下结果：

