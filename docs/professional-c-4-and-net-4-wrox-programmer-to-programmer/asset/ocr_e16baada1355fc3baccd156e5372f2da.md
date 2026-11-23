```
SqlDataAdapter daProduct = new SqlDataAdapter
('SELECT Name, StandardCost, ProductCategoryID FROM SalesLT.Product", conn);
daProduct.TableMappings.Add("Table", "Products");
daProduct.Fill(ds, "Products");
daCategory.Fill(ds, "Categories");
daRelation = ds.Relations.Add("Categories", ds.Tables["Categories"].Columns["ProductCategoryID"],
ds.Tables["Products"].Column["ProductCategoryID"]);
// Write the xml to a file so we can look at it later
ds.WriteXml("Products.xml", XmlWriteMode.WriteSchema);
daProductGridView.DataSource = ds.Tables[0];
// create the XmlDataDocument
doc = new XmlDataDocument(ds);
// Select the productname elements and load them in the grid
XmlNodeList nodeList =
doc.SelectNodes("//XMLProducts/Products");
foreach (XmlNode node in nodeList)
{
TextBox1.Text += node.InnerXml + "\\r\\n";
}
}
```

code snippet frmADOXML.cs

In the sample you are creating, there are two DataTables in the XML.Products DataSet: Products and Categories. You create a new relation on the ProductCategoryID column in both tables.

By using the same WriteXml() method call that you did in the previous example, you will get the following XML file (SuppProd.xml):

```
<?xml version="1.0" standalone="yes"?>
<XMLProducts>
<xs:schema id="XMLProducts" xmlns="" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
<xs:element name="XMLProducts" msdata:IsDataSet="true" msdata:Locale="en-US">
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
<xs:selector xpath="//Categories" />
```