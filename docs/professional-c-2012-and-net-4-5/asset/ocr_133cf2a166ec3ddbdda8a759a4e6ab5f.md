XmlDocument with it, or, as shown in the example, deserialize it and create an object in the same state that pd was in prior to serializing it (which is exactly what you’re doing with the second button).

Next, you add another button event handler to deserialize a new Products-based object, newPd. This time you use a FileStream object to read in the XML:

```
```csharp
private void button2_Click(object sender, EventArgs e)
{
    // create a reference to product type
    Product newPd;
    // new filestream to open serialized object
    FileStream f = new FileStream("serialprod.xml", FileMode.Open);
}
```
```

Again, you create a new XmlSerializer, passing in the type information of Product. You can then make the call to the Deserialize method. Note that you still need to do an explicit cast when you create the newPd object. At this point, newPd is in exactly the same state that pd was:

```
```csharp
// new serializer
XmlSerializer newSr = new XmlSerializer(typeof(Product));
//deserialize the object
newPd = (Product)newSr.Deserialize(f);
f.Close();
MessageBox.Show(newPd.ToString());
}
```
```

The message box should display the product ID, the product name, and the unit price of the object you just deserialized. This results from the ToString override that you implemented in the Product class.

What about situations in which you have derived classes and possibly properties that return an array? XmlSerializer has that covered as well. Here’s a slightly more complex example that deals with these issues.

First, you define three new classes, Product, BookProduct (derived from Product), and Inventory (which contains both of the other classes). Notice that again you have overridden the ToString method. This time you’re just going to list the items in the Inventory class:

```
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
```

```
```csharp
public class Inventory
{
    private Product[] stuff;
    public Inventory() { }
    // you have to create an entry for each data type
    XmlArrayItem(typeof(BookProduct)),
    XmlArrayItem(typeof(Product))]
    public Product[] InventoryItems
    {
        get { return stuff; }
        set { stuff = value; }
    }
    public override string ToString()
```
```