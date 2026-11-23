
set { unitsInOrder = value; }
}
[XmlElementAttribute()]
public short ReorderLevel {
    get { return reorderLevel; }
    set { reorderLevel = value; }
}
[XmlElementAttribute()]
public bool Discontinued {
    get { return discontinued; }
    set { discontinued = value; }
}
public override string ToString() {
    StringBuilder outText = new StringBuilder();
    outText.Append(ProductID);
    outText.Append(" ");
    outText.Append(productName);
    outText.Append(" *");
    outText.Append(unitPrice);
    return outText.ToString();
}
code snippet frmSerial.cs

The `XmlRootAttribute()` invocation in the attribute above the `Products` class definition identifies this class as a root element (in the XML file produced upon serialization). The attribute containing `XmlElementAttribute()` identifies that the member below the attribute represents an XML element.

You will also notice that the `ToString()` method has been overridden. This provides the string that the message box will show when you run the deserialization example.

If you look at the XML document created during serialization, you will see that it looks like any other XML document that you might have created, which is the point of the exercise:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Products xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
Discounts="0">
<ProductID>200</ProductID>
<ProductName>Serialize! Objects</ProductName>
<SupplierID>1</SupplierID>
<CategoryID>1</CategoryID>
<QuantityPerUnit></QuantityPerUnit>
<UnitPrice>1000</UnitPrice>
<UnitsInStock>100</UnitsInStock>
<UnitsOnOrder>100</UnitsOnOrder>
<ReorderLevel>1</ReorderLevel>
<Discontinued>false</Discontinued>
</Products>
```

There is nothing out of the ordinary here. You could use this any way that you would use an XML document. You could transform it and display it as HTML, load it into a DataSet using ADO.NET, load an XmlDocument with it or, as you can see in the example, deserialize it and create a object in the same state that pd was in prior to serializing it (which is exactly what you're doing with the second button).

Next, you added another button event handler to deserialize a new Products-based object, newPd. This time you use a FileStream object to read in the XML:

```csharp
private void button2_Click(object sender, EventArgs e)
{
//create a reference to product type
Product newPd;
// new filestream to open serialized object
FileStream f = new FileStream("serialprod.xml", FileMode.Open);
```

Once again, you create a new XmlSerializer, passing in the type information of Product. You can then make the call to the Deserialize() method. Note that you still need to do an explicit cast when you create the newPd object. At this point, newPd is in exactly the same state as pd was:

```csharp
// new serializer
XmlSerializer newXsr = new XmlSerializer(typeof(Product));
// deserialize the object
newPd = (Product)newXsr.Deserialize(f);
f.Close();
MessageBox.Show(newPd.ToString());
```

code snippet frmSerial.cs

The message box should show you the product ID, product name, and the unit price of the object you just deserialized. This comes from the ToString() override that you implemented in the Product class.

What about situations where you have derived classes and possibly properties that return an array? XmlSerializer has that covered as well. Here’s a slightly more complex example that deals with these issues.

First, you define three new classes, Product, BookProduct (derived from Product), and Inventory (which contains both of the other classes). Notice that once again you have overridden the ToString() method. This time you’re just going to list the items in the Inventory class:

```csharp
public class BookProduct : Product
{
    private string isbnNum;
    public BookProduct() { }
    public string ISBN
    {
        get { return isbnNum; }
        set { isbnNum = value; }
    }
}
```

```csharp
public class Inventory
{
    private Product[] stuff;
    public Inventory() { }
    // need to have an attribute entry for each data type
    [XmlArrayItem("Prod", typeof(Product)),
    XmlArrayItem("Book", typeof(BookProduct))]
    public Product[] InventoryItems
    {
        get { return stuff; }
        set { stuff = value; }
    }
    public override string ToString()
    {
        StringBuilder outText = new StringBuilder();
        foreach (Product prod in stuff)
        {
            outText.Append(prod.ProductName);
            outText.Append("\r\n");
        }
        return outText.ToString();
    }
}
```

code snippet frmSerial.cs

The Inventory class is the one of interest here. If you are to serialize this class, you need to insert an attribute containing XmlArrayItem constructors for each type that can be added to the array. You should note that XmlArrayItem is the name of the .NET attribute represented by the XmlArrayItemAttribute class.

The first parameter supplied to these constructors is what you would like the element name to be in the XML document that is created during serialization. If you leave off the ElementName parameter, the elements will be given the same name as the object type (Product and BookProduct in this case). The second parameter that must be specified is the type of the object.

There is also an XmlArrayAttribute class that you would use if the property were returning an array of objects or primitive types. Because you are returning different types in the array, you use XmlArrayItemAttribute, which allows the higher level of control.

In the button_Click() event handler, you create a new Product object and a new BookProduct object (newProd and newBook). You add data to the various properties of each object, and add the objects to a product array. You next create a new Inventory object and pass in the array as a parameter. You can then serialize the Inventory object to recreate it later.

```csharp
private void button_Click(object sender, EventArgs e)
{
    // create the XmlAttributes object
    XmlAttributes attrs = new XmlAttributes();

    // add the types of the objects that will be serialized
    attrs.XmlArrayItems.Add(new XmlArrayItemAttribute("Book",
        typeof(BookProduct)));
    attrs.XmlArrayItems.Add(new XmlArrayItemAttribute("Product",
        typeof(Product)));
    XmlAttributeOverrides attrOver = new XmlAttributeOverrides();
    // add to the attributes collection
    attrOver.Add(typeof(Inventory), "InventoryItems", attrs);

    // add the attributes collection
    XmlSerializer serializer = new XmlSerializer(typeof(Inventory),
        attrOver);

    Product newProd = new Product();
    BookProduct newBook = new BookProduct();
    newProd.ProductID = 100;
    newProd.ProductName = "Product Thing";
    newProd.SupplierID = 10;
    newBook.ProductID = 101;
    newBook.ProductName = "How to Use Your New Product Thing";
    newBook.SupplierID = 123456789;
    newBook.ISBN = "123456789";
    Product[] prodArray = { newProd, newBook };
    Inventory inv = new Inventory();
    inv.InventoryItems = prodArray;

    FileStream fs = new FileStream("inventory.xml",
        FileMode.Create);
    XmlSerializer serializer = new XmlSerializer(typeof(Inventory),
        attrOver);
    serializer.Serialize(fs, inv);
    fs.Close();
    webBrowser1.Navigate(AppDomain.CurrentDomain.BaseDirectory +
        "inventory.xml");
}
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<Inventory xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <Product Discount="0">
        <ProductID>106</ProductID>
        <ProductName>Things</ProductName>
        <SupplierID>0</SupplierID>
        <CategoryID>0</CategoryID>
        <UnitPrice>0</UnitPrice>
        <UnitsInStock>0</UnitsInStock>
        <UnitsOnOrder>0</UnitsOnOrder>
        <ReorderLevel>0</ReorderLevel>
        <Discontinued>false</Discontinued>
    </Product>
    <Book>
        <ProductID>10</ProductID>
        <ProductName>Order Your New Product Thing</ProductName>
        <SupplierID>10</SupplierID>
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

The button2_Click() event handler implements deserialization of the Inventory object. Note that you iterate through the array in the newly created newInv object to show that it is the same data:

```csharp
private void button2_Click(object sender, System.EventArgs e)
{
    Inventory newInv;
    FileStream f = new FileStream("order.xml", FileMode.Open);
    XmlSerializer newXmlSerializer = new XmlSerializer(typeof(Inventory));
    newInv = (Inventory)newXmlSerializer.Deserialize(f);
    Console.WriteLine("Product in newInv: InventorySystems");
    listBox1.Items.Add(prod.ProductName);
    f.Close();
}
```

## Serialization without Source Code Access

Well, this all works great, but what if you don't have access to the source code for the types that are being serialized? You can't add the attribute if you don't have the source. There is another way. You can use the XmlAttributes class and the XmlAttributeOverrides class. Together these classes enable you to accomplish exactly what you have just done, but without adding the attributes. This section leads to an example of how this works.

For this example, imagine that the Inventory, Product, and derived BookProduct classes are in a separate DLL and that you do not have the source. The Product and BookProduct classes are the same as in the previous example, but you should note that there are now no attributes added to the Inventory class:

```csharp
public class Inventory
{
    private Product[] stuff;
    public Inventory() { }
    public Product[] InventoryItems
    {
        get { return stuff; }
        set { stuff = value; }
    }
}
```

Next, you deal with the serialization in the button1_Click() event handler:

```csharp
private void button1_Click(object sender, System.EventArgs e)
{
```
