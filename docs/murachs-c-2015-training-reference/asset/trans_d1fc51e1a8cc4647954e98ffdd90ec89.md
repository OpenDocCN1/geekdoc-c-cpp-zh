
## Product 类的代码

```csharp
public class Product
{
    private string code;
    private string description;
    private decimal price;

    public Product()
    {
    }

    public Product(string code, string description, decimal price)
    {
        this.Code = code;
        this.Description = description;
        this.Price = price;
    }

    public string Code
    {
        get
        {
            return code;
        }
        set
        {
            code = value;
        }
    }

    public string Description
    {
        get
        {
            return description;
        }
        set
        {
            description = value;
        }
    }

    public decimal Price
    {
        get
        {
            return price;
        }
        set
        {
            price = value;
        }
    }

    public virtual string GetDisplayText(string sep) =>
        Code + sep + Price.ToString("c") + sep + Description;
}
```

## Book 类的代码

```csharp
public class Book : Product
{
    private string author;

    public Book()
    {
    }

    public Book(string code, string description, string author,
        decimal price) : base(code, description, price)
    {
        this.Author = author;
    }

    public string Author
    {
        get
        {
            return author;
        }
        set
        {
            author = value;
        }
    }

    public override string GetDisplayText(string sep) =>
        base.GetDisplayText(sep) + " (" + Author + ")";
}
```

### 描述

- Book 类继承 Product 类。它添加了名为 Author 的属性，并重写了 GetDisplayText 方法。

## Software 类的代码

```csharp
public class Software : Product
{
    private string version;

    public Software()
    {
    }

    public Software(string code, string description, string version,
        decimal price) : base(code, description, price)
    {
        this.Version = version;
    }

    public string Version
    {
        get
        {
            return version;
        }
        set
        {
            version = value;
        }
    }

    public override string GetDisplayText(string sep) =>
        base.GetDisplayText(sep) + ", Version " + Version;
}
```

### 描述

- Software 类继承 Product 类。它添加了名为 Version 的属性，并重写了 GetDisplayText 方法。

## ProductList 类的代码

图 14-12 显示了 ProductList 类的代码，该类用于保存由产品维护应用程序维护的 Book 和 Software 对象。该类继承 List<Product> 类。因此，ProductList 类的基本功能（例如保存多个 Product 对象的能力）由基类提供。例如，尽管 ProductList 类未提供索引器或 Remove 方法的代码，但这两个成员都可从 ProductList 类使用，因为它们可从基类使用。

但是，ProductList 类确实提供了一个 Add 方法的实现，用于隐藏 List<Product> 类中可用的 Add 方法。首先，此 Add 方法的声明使用 new 关键字来指示它隐藏而不是重写基类中的 Add 方法。由于此方法在基类中未声明为 virtual，因此这是修改此方法的唯一方式。然后，此方法的主体使用 base 关键字调用 List<Product> 类的 Insert 方法，将传递给该方法的 Product 对象插入列表的开头。因此，此版本 ProductList 类的 Add 方法将产品添加到列表的开头，而不是添加到列表的末尾。虽然这可能不是大多数列表所需的行为，但它确实展示了如何通过隐藏基类中的方法来更改子类的功能。

ProductList 类的最后两个方法（Fill 和 Save 方法）不可从基类使用。这些方法可用于将产品列表读取或写入数据存储。例如，Fill 方法调用 ProductDB 类的 GetProducts 方法，将 Products 文件中的产品加载到产品列表中。然后，它使用 foreach 循环通过调用基类的 Add 方法将列表中的每个产品添加到基列表。相反，Save 方法调用 ProductDB 类的 SaveProducts 方法，将 ProductList 类的当前实例保存到 Products 文件中。

## ProductList 类的代码

```csharp
public class ProductList : List<Product>
{
    // Modify the behavior of the Add method of the List<Product> class
    public new void Add(Product p) => base.Insert(0, p);

    // Provide two additional methods
    public void Fill()
    {
        List<Product> products = ProductDB.GetProducts();
        foreach (Product product in products)
            base.Add(product);
    }

    public void Save() => ProductDB.SaveProducts(this);
}
```

### 描述

- 此版本的 ProductList 类继承 .NET Framework 的 List<> 类。因此，它不需要定义 List<> 实例变量，因为该类本身就是一种 List<> 类型。

## 产品维护窗体的代码

图 14-13 显示了此版本产品维护窗体的代码。首先需要注意的代码是 FillProductListBox 方法的代码。你可能记得，第 13 章中产品维护窗体的此方法代码必须使用 for 循环以及 ProductList 类的索引器来处理产品列表。相比之下，由于本章中的 ProductList 类继承 List<Product> 类，它可以使用 foreach 循环来处理产品列表。你将在下一章中了解更多关于使以这种方式处理集合成为可能的功能。

你还可以在此 foreach 循环中看到多态性的作用。在这里，将文本添加到列表框 Items 集合的语句会为每个产品调用 GetDisplayText 方法。由于 GetDisplayText 是一个虚方法，由 Book 类和 Software 类重写，因此此代码对 Book 对象调用 Book 类的 GetDisplayText 方法，对 Software 对象调用 Software 类的 GetDisplayText 方法。要确认确实如此，你可以回顾图 14-10 和 14-11 以查看这两个方法之间的差异，并可以回顾图 14-8 以查看结果显示中的差异。

## 产品维护窗体的代码

```csharp
public partial class frmProductMain : Form
{
    public frmProductMain()
    {
        InitializeComponent();
    }

    private ProductList products = new ProductList();

    private void frmProductMain_Load(object sender, EventArgs e)
    {
        products.Fill();
        FillProductListBox();
    }

    private void FillProductListBox()
    {
        lstProducts.Items.Clear();
        foreach (Product p in products)
            lstProducts.Items.Add(p.GetDisplayText("\t"));
    }

    private void btnAdd_Click(object sender, EventArgs e)
    {
        frmNewProduct newForm = new frmNewProduct();
        Product product = newForm.GetNewProduct();
        if (product != null)
        {
            products.Add(product);
            products.Save();
            FillProductListBox();
        }
    }

    private void btnDelete_Click(object sender, EventArgs e)
    {
        int i = lstProducts.SelectedIndex;
        if (i != -1)
        {
            Product product = products[i];
            string message = "Are you sure you want to delete "
                + product.Description + "?";
            DialogResult button =
                MessageBox.Show(message, "Confirm Delete",
                MessageBoxButtons.YesNo);
            if (button == DialogResult.Yes)
            {
                products.Remove(product);
                products.Save();
                FillProductListBox();
            }
        }
    }

    private void btnExit_Click(object sender, EventArgs e)
    {
        this.Close();
    }
}
```

