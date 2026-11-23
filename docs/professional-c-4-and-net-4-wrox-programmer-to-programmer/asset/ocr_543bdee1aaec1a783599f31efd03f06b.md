```
<Book Discount="0">
    <ProductID>1010</ProductID>
    <ProductName>Buy Your New Product Thing</ProductName>
    <SupplierID>10</SupplierID>
    <CategoryID>0</CategoryID>
    <UnitPrice>0</UnitPrice>
    <UnitsInStock>0</UnitsInStock>
    <UnitsOnOrder>0</UnitsOnOrder>
    <ReorderLevel>0</ReorderLevel>
    <Discontinued>false</Discontinued>
    <ISBN>123456789</ISBN>
</Book>
```

As you can see, you get the same XML as you did with the earlier example. To deserialize this object and recreate the Inventory-based object that you started out with, you need to create all of the same XmlAttributes, XmlElementAttribute, and XmlAttributeOverrides objects that you created when you serialized the object. After you do that, you can read in the XML and recreate the Inventory object just as you did before. Here is the code to deserialize the Inventory object just as you did before.

```
private void button2_Click(object sender, System.EventArgs e)
{
    //create the new XmlAttributes collection
    XmlAttributes attrs=new XmlAttributes();
    //add the type information to the elements collection
    attrs.XmlElements.Add(new XmlElementAttribute("Book",typeof(BookProduct)));
    attrs.XmlElement.Add(new XmlElementAttribute("Product",typeof(Product)));
    XmlAttributeOverrides attrOver=new XmlAttributeOverrides();
    //add to the Attributes collection
    attrOver.Add(typeof(Inventory),"InventoryItems",attrs);
    //need a new Inventory object to deserialize to
    Inventory newInv;
    //deserialize and load data into the listbox from .\Inventory.xml
    FileStream f=new FileStream(@".\Inventory.xml",FileMode.Open);
    XmlSerializer newSr=new XmlSerializer(typeof(Inventory),attrOver);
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

Note that the first few lines of code are identical to the code you used to serialize the object.

The System.Xml.XmlSerialization namespace provides a very powerful tool set for serializing objects to XML. By serializing and deserializing objects to XML instead of to binary format, you are given the option of doing something else with this XML, greatly adding to the flexibility of your designs.

# LINQ TO XML AND .NET

With the introduction of LINQ to the .NET Framework, the focus was on easy access to the data that you want to use in your applications. One of the main data stores in the application space is XML and, therefore, it really was a natural evolution to create the LINQ to XML implementation.