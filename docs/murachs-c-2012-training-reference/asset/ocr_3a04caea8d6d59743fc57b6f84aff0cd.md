# The code for the cloneable Product class

```
public class Product : IDisplayable, ICloneable
{
    public string Code { get; set; }
    public string Description { get; set; }
    public decimal Price { get; set; }

    public Product(string Code, string Description, decimal Price)
    {
        this.Code = Code;
        this.Description = Description;
        this.Price = Price;
    }

    public string GetDisplayText(string sep)
    {
        return this.Code + sep + this.Description
            + sep + this.Price.ToString("C");
    }

    public object Clone()
    {
        Product p = new Product();
        p.Code = this.Code;
        p.Description = this.Description;
        p.Price = this.Price;
        return p;
    }
}
```

# Code that creates and clones a Product object

```
Product p1 = new Product("JSE6", "Murach's Java SE 6", 54.50m);
Product p2 = (Product)p1.Clone();
p2.Code = "JAVA";
p2.Description = "Murach's Java Programming";
Console.WriteLine(p1.GetDisplayText("\n") + "\n");
Console.WriteLine(p2.GetDisplayText("\n") + "\n");
```

# The output that's displayed by the code shown above

```
JSE6
Murach's Java SE 6
$54.50

JAVA
Murach's Java Programming
$54.50
```