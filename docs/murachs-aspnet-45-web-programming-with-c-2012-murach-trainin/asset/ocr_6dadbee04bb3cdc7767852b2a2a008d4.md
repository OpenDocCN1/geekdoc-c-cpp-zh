# The code for the Product class

```
public class Product
{
    public string ProductID { get; set; }
    public string Name { get; set; }
    public string ShortDescription { get; set; }
    public string LongDescription { get; set; }
    public decimal UnitPrice { get; set; }
    public string ImageFile { get; set; }
}
```

# The code for the CartItem class

```
public class CartItem
{
    //constructors that create an empty CartItem object or one with values
    public CartItem() { }
    public CartItem(Product product, int quantity)
    {
        this.Product = product;
        this.Quantity = quantity;
    }

    //public properties for a CartItem object
    public Product Product { get; set; }
    public int Quantity { get; set; }

    //method that adds the quantity to the current quantity
    public void AddQuantity(int quantity)
    {
        this.Quantity += quantity;
    }

    //method that formats an item's name, quantity and price in one line
    public string Display()
    {
        string displayString = string.Format("{0} ({1} at {2} each)",
            Product.Name, Quantity.ToString(),
            Product.UnitPrice.ToString("c"));
        return displayString;
    }
}
```

# Description

+   - The Product class represents a product.
+   - The CartItem class represents a product that the user has added to the shopping cart plus the quantity ordered.
+   - The Product and CartItem classes are defined with auto-implemented properties. However, if you need to do more than just store the property values, you need to use private fields that are accessible through standard properties.
+   - The Display method uses the Format method of the string object to format the item's properties in a single line that can be used in the Cart.