
created from the Product class with identical values. Then, the products are compared in an if statement using the == operator. Because both products have the same Code, Description, and Price values, this comparison returns true. If the Product class didn't override the == operator, however, this comparison would return false because the p1 and p2 variables refer to different instances of the Product class, even though they both have the same values.
Before I go on, you might want to consider why it's necessary for the == operator to be static. If it weren't, you would have to call it from an instance of the Product class, for example, p1. But what if p1 was null? In other words, what if p1 didn't refer to an instance of the Product class? In that case, you couldn't use the == operator. To work with null operands, then, overloaded operators must be declared as static.

## An enhanced version of the Product Maintenance application

Now that you've learned the techniques for enhancing your classes, the topics that follow present an enhanced version of the Product Maintenance application that uses those enhancements. From the user's standpoint, this application operates exactly like the one that was presented in chapter 12. The only difference is that the classes in this version of the application are implemented differently. Specifically, the ProductList class includes the additional members that are shown in figure 13-2.

Because the code for the Product class is the same as the Product class presented in chapter 12, I won't repeat it here. Similarly, the New Product form that's used in this version of the Product Maintenance application is identical to the code shown in chapter 12. As a result, I won't repeat code either. Finally, like the application in chapter 12, you should know that this application will work with any of the three versions of the ProductDB class that are presented in chapters 21 and 22.

## The code for the ProductList class

Figure 13-10 shows the code for the ProductList class, which stores a collection of Product objects. To help you follow it, I've highlighted some of the critical statements.

As you can see, this class begins by declaring a List<Product> object named products. This instance variable is used to store the product list. Next, the ProductList class declares a delegate named ChangeHandler and an event named Changed that uses this delegate. This event is raised whenever the contents of the product list is changed.

The two indexers for this class let users of the class access a specific product in the list by specifying an integer value or a product code. Since these indexers are similar to the two indexers in figure 13-3, you shouldn't have any trouble understanding how they work. The main difference is that the set accessor for the first indexer raises the Changed event to indicate that the contents of the products list have been changed.

The Fill method of the ProductList class, shown on page 2 of this listing, calls the GetProducts method of the ProductDB class to get the products from a file. Similarly, the Save method calls the SaveProducts method of this class to save the products to a file.

The ProductList class also provides two overloads for the Add method: one that accepts a Product object and one that accepts a code, description and price. It also includes a Remove method that removes the specified Product object. As you can see, all three of these methods raise the Changed event.

Finally, this class provides an overloaded + operator and an overloaded - operator. The overloaded + operator calls the first Add method to add the specified object to the product list and then returns the updated product list. Similarly, the - operator calls the Remove method to remove the specified product from the product list and then returns the updated product list.

```csharp
public class ProductList
{
    private List<Product> products;

    public delegate void ChangeHandler(ProductList products);
    public event ChangeHandler Changed;

    public ProductList()
    {
        products = new List<Product>();
    }

    public int Count
    {
        get
        {
            return products.Count;
        }
    }

    public Product this[int i]
    {
        get
        {
            if (i < 0)
            {
                throw new ArgumentOutOfRangeException(i.ToString());
            }
            else if (i >= products.Count)
            {
                throw new ArgumentOutOfRangeException(i.ToString());
            }
            return products[i];
        }
        set
        {
            products[i] = value;
            Changed(this);
        }
    }

    public Product this[string code]
    {
        get
        {
            foreach (Product p in products)
            {
                if (p.Code == code)
                    return p;
            }
            return null;
        }
    }
}
```

```csharp
public void Fill()
{
    products = ProductDB.GetProducts();
}

public void Save()
{
    ProductDB.SaveProducts(products);
}

public void Add(Product product)
{
    products.Add(product);
    Changed(this);
}

public void Add(string code, string description, decimal price)
{
    Product p = new Product(code, description, price);
    products.Add(p);
    Changed(this);
}

public void Remove(Product product)
{
    products.Remove(product);
    Changed(this);
}

public static ProductList operator + (ProductList pl, Product p)
{
    pl.Add(p);
    return pl;
}

public static ProductList operator - (ProductList pl, Product p)
{
    pl.Remove(p);
    return pl;
}
}
```

## The code for the Product Maintenance form

Figure 13-11 shows the code for the enhanced version of the Product Maintenance form. Because most of this code is the same as in chapter 12, I’ve highlighted the key differences here.

First, the products variable that’s used by the class to store Product objects is a ProductList object, not a List<Product> object. As a result, this version of the application can use the features of the ProductList class, such as the indexer, the Fill and Save methods, the overloaded + and – operators, and the Changed event.

In the Load event handler for the form, the ChangeHandler delegate is used to wire the HandleChange method (which appears at the end of the listing) to the Changed event of the products object. As you have seen in the ProductList class, this event is raised any time a product is added, removed from, or changed in the product list. Then, the HandleChange method calls the Save method of the products object to save the new list, and it calls the FillProductListBox method to refresh the list box.

After it wires the Changed event, the Load event handler calls the Fill method of the products object to fill the product list. Then, it calls the FillProductListBox method to fill the list box. Notice that this method uses a for loop to retrieve each product in the product list by its index.

The Click event handler for the Add button calls the GetNewProduct method of the New Product form to get a new product. Then, if the Product object that’s returned by this method isn’t null, the += operator is used to add the product to the product list.

The Click event handler for the Delete button uses an indexer of the ProductList class to retrieve the selected product from the product list. Then, assuming the user confirms that the product should be deleted, it uses the -= operator to remove the product from the list.

```csharp
private ProductList products = new ProductList();

private void frmProductMain_Load(object sender, System.EventArgs e)
{
    products.Changed += new ProductList.ChangeHandler(HandleChange);
    products.Fill();
    FillProductListBox();
}

private void FillProductListBox()
{
    Product p;
    lstProducts.Items.Clear();
    for (int i = 0; i < products.Count; i++)
    {
        p = products[i];
        lstProducts.Items.Add(p.GetDisplayText("\t"));
    }
}

private void btnAdd_Click(object sender, System.EventArgs e)
{
    frmNewProduct newForm = new frmNewProduct();
    Product product = newForm.GetNewProduct();
    if (product != null)
    {
        products += product;
    }
}

private void btnDelete_Click(object sender, System.EventArgs e)
{
    int i = lstProducts.SelectedIndex;
    if (i != -1)
    {
        Product product = products[i];
        string message = "Are you sure you want to delete "
            + product.Description + "?";
        DialogResult button = MessageBox.Show(message, "Confirm Delete",
            MessageBoxButtons.YesNo);
        if (button == DialogResult.Yes)
        {
            products -= product;
        }
    }
}

private void btnExit_Click(object sender, System.EventArgs e)
{
    this.Close();
}

private void HandleChange(ProductList products)
{
    products.Save();
    FillProductListBox();
}
```
