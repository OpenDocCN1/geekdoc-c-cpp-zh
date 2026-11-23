

和 name，另一个添加了 mode 参数。此 mode 是一个枚举，包含以下可能的值：

- IgnoreSchema
- WriteSchema
- DiffGram

如果不希望 WriteXml 在 XML 文件开头写入内联架构，请使用 IgnoreSchema；如果需要架构，请使用 WriteSchema 参数。DiffGram 显示 DataSet 中编辑前后的数据。

```
//write the xml from the dataset to the memory stream
ds.WriteXml(strmWrite, XmlWriteMode.IgnoreSchema);

memoryStream.Position = 0;

//read from the memory stream to a XmlDocument object
doc.Load(strmRead);

//get all of the products elements
XmlNodeList nodeList = doc.SelectNodes("//XMLProducts/Products");
textBox1.Text = "";

foreach (XmlNode node in nodeList)
{
    textBox1.Text += node.InnerXml + "\\n\\n";
}
```

图 34-5 显示列表中的数据以及绑定的数据网格。

![](img/9fdff676649c44eb6299d9627f96c2c3_1081_0.png)

## 图 34-5

如果您只需要架构，可以改用 WriteXmlSchema。此方法有四个重载。第一个重载接受一个字符串，即要将 XML 文档写入到的路径和文件名。第二个重载使用基于 XmlWriter 类的对象。第三个重载使用基于 TextWriter 类的对象。第四个重载派生自 Stream 类。

此外，如果您想将 XML 文档持久化到磁盘，可以使用类似下面的代码：

```
string file = @"c:\\test\\product.xml";
ds.WriteXml(file);
```

这将在磁盘上生成一个格式正确的 XML 文档，可由其他系统、DataSet 或其他应用程序或网站读取。因为未指定 XmlMode 参数，此 XmlDocument 将包含架构。在此示例中，您将流作为参数传递给 XmlDocument.Load 方法。

您现在有两种数据视图，但更重要的是，您可以使用两种不同的模型来操作数据。您可以使用 System.Data 命名空间来处理数据，也可以在数据上使用 System.Xml 命名空间。这使得您的应用程序设计非常灵活，因为现在您不再局限于只使用一个对象模型进行编程。这就是 ADO.NET 和 System.Xml 组合的真正威力。您拥有相同数据的多个视图以及多种访问数据的方式。

以下示例通过消除三个流并使用 System.Xml 命名空间中内置的一些 ADO 功能来简化此过程。您需要更改模块级别的代码行，

```
private XmlDocument doc = new XmlDocument();
```

为：

```
private XmlDataDocument doc;
```

您需要这样做是因为您现在使用的是 XmlDataDocument。代码如下：

```
private void button3_Click(object sender, EventArgs e)
{
    XmlDataDocument doc;
    //create a dataset
    DataSet ds = new DataSet("XMLProducts");
    //connect to the northwind database and
    //select all of the rows from products table
    SqlConnection conn = new SqlConnection(_connectString);
    SqlDataAdapter da = new SqlDataAdapter(
    "SELECT Name, StandardCost FROM SalesLT.Product", conn);
    //Fill the dataset
    da.Fill(ds, "Products");
    ds.WriteXml("sample.xml", XmlWriteMode.WriteSchema);
    //load data into grid
    dataGrid1.DataSource = ds.Tables[0];
    doc = new XmlDataDocument(ds);
    // get all of the products elements
    XmlNodeList nodeList = doc.GetElementsByTagName("Products");
    foreach(XmlNode node in nodeList)
    {
    textBox1.Text += node.InnerXml + "\r\n";
    }
}
```

如您所见，将 DataSet 对象加载到 XML 文档中的代码已简化。您不再使用 XmlDocument 类，而是使用 XmlDataDocument 类。此类专门用于与 DataSet 对象一起使用数据。

XmlDataDocument 基于 XmlDocument 类，因此具有 XmlDocument 类的所有功能。主要区别之一是 XmlDataDocument 的重载构造函数。请注意实例化 XmlDataDocument (doc) 的代码行：

```
doc = new XmlDataDocument(ds);
```

它将您创建的 DataSet 对象 ds 作为参数传入。这会从 DataSet 创建 XML 文档，因此您不必使用 Load 方法。事实上，如果不将 DataSet 作为参数传入即实例化新的 XmlDataDocument 对象，则它将包含名为 NewDataSet 的 DataSet，该 DataSet 在表集合中没有 DataTables。还有一个 DataSet 属性，您可以在创建基于 XmlDataDocument 的对象后对其进行设置。

假设您在 DataSet.Fill 调用后添加以下代码行：

```
ds.WriteXml("c:\\test\\sample.xml", XmlWriteMode.WriteSchema);
```

在这种情况下，将在 c:\\test 文件夹中生成以下 XML 文件 sample.xml：

```
<?xml version="1.0" standalone="yes"?>
<XMLProducts>
<xs:schema id="XMLProducts" xmlns="" xmlns:xs="http://www.w3.org/2001/XMLSchema"
xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
<xs:element name="XMLProducts" msdata:IsDataSet="true"
  msdata:UseCurrentLocale="true">
  <xs:choice minOccurs="0" maxOccurs="unbounded">
    <xs:element name="Products">
      <xs:complexType>
        <xs:sequence>
          <xs:element name="Name" type="xs:string" minOccurs="0" />
          <xs:element name="StandardCost" type="xs:decimal" minOccurs="0" />
        </xs:sequence>
      </xs:complexType>
    </xs:element>
  </xs:choice>
</xs:complexType>
</xs:element>
</xs:schema>
<Products>
  <Name>HL Road Frame-Black, 58</Name>
  <StandardCost>1059.3100</StandardCost>
</Products>
<Products>
  <Name>HL Road Frame-Red, 58</Name>
  <StandardCost>1059.3100</StandardCost>
</Products>
<Products>
  <Name>Sport-100 Helmet, Red</Name>
  <StandardCost>13.0863</StandardCost>
</Products>
</XMLProducts>
```

仅显示了前几个 Products 元素。实际 XML 文件将包含 Northwind 数据库中 Products 表的所有产品。

## 转换关系数据

对于单个表来说，这看起来足够简单，但关系数据（例如 DataSet 中的多个 DataTables 和 Relations）呢？它们的工作方式完全相同。以下是使用两个相关表的示例（代码文件 frmADOXML.cs）：

```
private void button5_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    DataSet ds = new DataSet("XMLProducts");
    SqlConnection conn = new SqlConnection(connectString);
    SqlDataAdapter daCategory = new SqlDataAdapter(
        "SELECT Name, StandardCost, ProductCategoryID FROM SalesLT.Product", conn);
    SqlDataAdapter daProduct = new SqlDataAdapter(
        "SELECT ProductCategoryID, Name FROM SalesLT.ProductCategory", conn);
    //Fill the DataSet
    daCategory.Fill(ds, "ProductCategories");
    daProduct.Fill(ds, "Products");
    //Add the relation
    ds.Relations.Add("CatProd",
        ds.Tables["Categories"].Columns["ProductCategoryID"],
        ds.Tables["Products"].Columns["ProductCategoryID"]);
    //Write the XML to a file so we can look at it later
    ds.WriteXml("Products.xml", XmlWriteMode.WriteSchema);
    //Load data into grid
    dataGridView1.DataSource = ds.Tables[0];
    //...
    doc = new XmlDataDocument(ds);
    //Select the productname elements and load them in the grid
    XmlNodeList nodeList = doc.SelectNodes("//XMLProducts/Products");
    textBox1.Text = "";
    foreach (XmlNode node in nodeList)
    {
        textBox1.Text += node.InnerXml + "\r\n";
    }
}
```

在您创建的示例中，XMLProducts DataSet 包含两个 DataTables：Products 和 Categories。您在两个表的 ProductCategoryID 列上创建一个新关系。

通过使用与前面示例中相同的 WriteXml 方法调用，您将得到以下 XML 文件（代码文件 SuppProd.xml）：

```
<?xml version="1.0" standalone="yes"?>
<XMLProducts>
<xs:schema id="XMLProducts" xmlns="" xmlns:xs="http://www.w3.org/2001/XMLSchema"
xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
<xs:element name="XMLProducts" msdata:IsDataSet="true"
msdata:UseCurrentLocale="true">
<xs:complexType>
<xs:choice minOccurs="0" maxOccurs="unbounded">
<xs:element name="Products">
<xs:complexType>
<xs:sequence>
<xs:element name="Name" type="xs:string" minOccurs="0" />
<xs:element name="StandardCost" type="xs:decimal" minOccurs="0" />
<xs:element name="ProductCategoryID" type="xs:int" minOccurs="0" />
</xs:sequence>
</xs:complexType>
</xs:element>
<xs:element name="Categories">
<xs:complexType>
<xs:sequence>
<xs:element name="ProductCategoryID" type="xs:int" minOccurs="0" />
<xs:element name="Name" type="xs:string" minOccurs="0" />
</xs:sequence>
</xs:complexType>
</xs:element>
</xs:choice>
</xs:complexType>
<xs:unique name="Constraint1">
<xs:selector xpath=".//Categories" />
<xs:field xpath="ProductCategoryID" />
</xs:unique>
<xs:keyref name="Relation1" refer="Constraint1">
<xs:selector xpath=".//Products" />
<xs:field xpath="ProductCategoryID" />
</xs:keyref>
</xs:element>
</xs:schema>
<Products>
<Name>HL Road Frame - Black, 58</Name>
<StandardCost>1059.3100</StandardCost>
<ProductCategoryID>18</ProductCategoryID>
</Products>
<Products>
<Name>HL Road Frame - Red, 58</Name>
<StandardCost>1059.3100</StandardCost>
<ProductCategoryID>18</ProductCategoryID>
</Products>
</XMLProducts>
```

