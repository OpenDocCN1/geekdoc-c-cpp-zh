

## 产品维护表单

![](img/02fb839fef7d0d6dbcc9389ed7c298da_458_0.png)

## 新建产品表单的两个版本

![](img/02fb839fef7d0d6dbcc9389ed7c298da_458_1.png)

## 描述

- 此版本的产品维护应用程序处理两种类型的产品：图书和软件。
- 新建产品表单包含一个单选按钮，允许用户选择创建图书或软件产品。第三个文本框的标签会根据所选选项而更改。

## Product、Book 和 Software 类的代码

图 14-9 至 14-11 显示了 Product 基类及其两个子类 Book 和 Software 的代码。您在之前的图中已看到这部分代码的片段，因此大部分内容应该已经很熟悉了。

如图 14-9 所示，Product 类是 Book 和 Software 类的基类。它与您在第 12 章中看到的 Product 类的早期版本几乎相同。事实上，唯一的显著区别是 GetDisplayText 方法指定了 virtual 关键字。这样，该方法就可以被 Book 和 Software 类重写。

如图 14-10 所示，Book 类指定 Product 类为其基类。然后，它声明一个私有实例变量来保存 Author 属性的值。该属性使用 get 和 set 访问器定义，这些访问器只是返回实例变量的值，并将该变量的值设置为传递给该属性的值。

Book 类提供两个构造函数。第一个是空构造函数，允许您使用默认值创建新的 Book 对象。第二个构造函数允许您为新的 Book 对象指定代码、描述、作者和价格。该构造函数调用基类构造函数来初始化 Code、Description 和 Price 属性。因此，该构造函数的主体只是一行代码，用于初始化 Author 属性。

Book 类的重写 GetDisplayText 方法调用基类 GetDisplayText 方法来获取包含代码、价格和描述的字符串。然后，它在字符串末尾添加括号中的作者姓名。

如图 14-11 所示，Software 类与 Book 类类似，但它添加了一个名为 Version 的属性。它也提供一个构造函数，该构造函数在初始化 Version 属性之前调用基类构造函数来初始化 Code、Description 和 Price 属性。它还通过调用基类 GetDisplayText 方法，然后将版本信息添加到返回的字符串末尾来重写 GetDisplayText 方法。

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

   public virtual string GetDisplayText(string sep)
   {
      return Code + sep + Price.ToString("c") + sep + Description;
   }
}
```

图 14-9 Product 类的代码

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

    public override string GetDisplayText(string sep)
    {
        return base.GetDisplayText(sep) + " (" + Author + ")";
    }
}
```

## 描述

- Book 类继承 Product 类。它添加了一个名为 Author 的属性并重写 GetDisplayText 方法。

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

    public override string GetDisplayText(string sep)
    {
        return base.GetDisplayText(sep) + ", Version " + Version;
    }
}
```

## 描述

- Software 类继承 Product 类。它添加了一个名为 Version 的属性并重写 GetDisplayText 方法。

## ProductList 类的代码

图 14-12 显示了 ProductList 类的代码，该类用于保存由产品维护应用程序维护的 Book 和 Software 对象。该类继承 List<Product> 类。因此，ProductList 类的基本功能（例如保存多个 Product 对象的能力）由基类提供。例如，尽管 ProductList 类不提供索引器或 Remove 方法的代码，但这两个成员都可从 ProductList 类使用，因为它们可从基类使用。

但是，ProductList 类确实提供了一个 Add 方法的实现，该实现隐藏了 List<Product> 类中可用的 Add 方法。首先，此 Add 方法的声明使用 new 关键字来指示它隐藏而不是重写基类中的 Add 方法。由于该方法在基类中未声明为 virtual，因此这是修改此方法的唯一方法。然后，该方法内的语句使用 base 关键字调用 List<Product> 类的 Insert 方法，将传递给该方法的 Product 对象插入列表的开头。因此，此版本 ProductList 类的 Add 方法将产品添加到列表开头，而不是添加到列表末尾。虽然这可能不是您大多数列表所期望的行为，但它确实展示了如何通过隐藏基类中的方法来更改子类的功能。

ProductList 类的最后两个方法（Fill 和 Save 方法）不可从基类使用。这些方法可用将产品列表读取或写入数据存储。例如，Fill 方法调用 ProductDB 类的 GetProducts 方法将 Products 中的产品加载到产品列表中。然后，它使用 foreach 循环通过调用基类的 Add 方法将列表中的每个产品添加到基列表。相反，Save 方法调用 ProductDB 类的 SaveProducts 方法将 ProductList 类的当前实例保存到 Products 文件。

## ProductList 类的代码

```csharp
public class ProductList : List<Product>
{
    // Modify the behavior of the Add method of the List<Product> class
    public new void Add(Product p)
    {
        base.Insert(0, p);
    }

    // Provide two additional methods
    public void Fill()
    {
        List<Product> products = ProductDB.GetProducts();
        foreach (Product product in products)
            base.Add(product);
    }

    public void Save()
    {
        ProductDB.SaveProducts(this);
    }
}
```

## 描述

- 此版本的 ProductList 类继承 .NET Framework 的 List<Product> 类。因此，它不需要定义 List<Product> 实例变量，因为该类本身就是 List<Product> 类的一种类型。

