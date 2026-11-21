

在此代码示例中，productsQuery 现在是一个可枚举列表，其中填充了来自 Products 表的信息。当你遍历数据时，LINQ to SQL 将从此列表中检索数据，而不是向数据库发送获取请求。

## 连接表并创建关系

LINQ to SQL 支持 join 查询运算符，用于合并和检索存储在多个表中的相关数据。例如，Northwind 数据库中的 Products 表保存了每个产品的供应商 ID。如果你想了解每个供应商的名称，则需要查询 Suppliers 表。Suppliers 表包含 CompanyName 列，该列指定供应商公司的名称，以及 ContactName 列，该列包含处理 Northwind Traders 订单的供应商公司联系人的姓名。你可以像这样定义包含相关订单信息的实体类（数据库中的 SupplierName 列是必填的，但 ContactName 允许 null 值）：

```
[Table(Name = "Suppliers")]
public class Supplier
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int SupplierID { get; set; }

    [Column(CanBeNull = false)]
    public string CompanyName { get; set; }

    [Column]
    public string ContactName { get; set; }
}
```

然后，你可以实例化 Table<Product> 和 Table<Supplier> 集合，并定义一个 LINQ to SQL 查询来连接这些表，如下所示：

```
DataContext db = new DataContext(...);
Table<Product> products = db.GetTable<Product>();
Table<Supplier> suppliers = db.GetTable<Supplier>();
var productsAndSuppliers =
    from p in products
    join s in suppliers
    on p.SupplierID equals s.SupplierID
    select new { p.ProductName, s.CompanyName, s.ContactName };
```

当你遍历 productsAndSuppliers 集合时，LINQ to SQL 将执行一个 SQL SELECT 语句，该语句基于两个表中的 SupplierID 列连接数据库中的 Products 和 Suppliers 表，并获取数据。

但是，使用 LINQ to SQL 时，你可以将表之间的关系作为实体类定义的一部分来指定。LINQ to SQL 随后可以自动获取每个产品的供应商信息，而无需你构建可能复杂且容易出错的连接语句。回到产品和供应商示例，这些表在 Northwind 数据库中具有多对一关系：每个产品由单个供应商提供，但单个供应商可以提供多个产品。换一种方式表述这种关系，Products 表中的一行可以通过两个表中的 SupplierID 列引用 Suppliers 表中的单一行，但 Suppliers 表中的一行可以引用 Products 表中的一整组行。LINQ to SQL 提供 EntityRef<TEntity> 和 EntitySet<TEntity> 泛型类型来建模这种类型的关系。首先以 Product 实体类为例，你可以使用 EntityRef<Supplier> 类型定义与 Supplier 实体类之间关系的“一”端，如下所示：

```
[Table(Name = "Products")]
public class Product
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int ProductID { get; set; }
    ...
    [Column]
    public int? SupplierID { get; set; }
    ...
    private EntityRef<Supplier> supplier;
    [Association(Storage = "supplier", ThisKey = "SupplierID", OtherKey = "SupplierID")]
    public Supplier Supplier
    {
        get { return this.supplier.Entity; }
        set { this.supplier.Entity = value; }
    }
}
```

私有 supplier 字段是对 Supplier 实体类实例的引用。公共 Supplier 属性提供对该引用的访问。Association 特性指定 LINQ to SQL 如何定位并填充此属性的数据。Storage 参数标识用于存储对 Supplier 对象引用的私有字段。ThisKey 参数指示 LINQ to SQL 应使用 Product 实体类中的哪个属性来定位要为此产品引用的 Supplier，而 OtherKey 参数指定 LINQ to SQL 应将 Supplier 表中的哪个属性与 ThisKey 参数的值进行匹配。在此示例中，Product 和 Supplier 表通过两个实体中的 SupplierID 属性进行连接。

> 注意 Storage 参数实际上是可选的。如果指定它，LINQ to SQL 在填充时会直接访问相应的数据成员，而不是通过 set 访问器。set 访问器对于手动填充或更改 EntityRef<TEntity> 属性所引用的实体对象的应用程序是必需的。尽管在此示例中 Storage 参数实际上是多余的，但建议将其包含在内。

Supplier 属性中的 get 访问器通过使用 EntityRef<Supplier> 类型的 Entity 属性返回对 Supplier 实体的引用。set 访问器用对 Supplier 实体的引用填充此属性。

你可以使用 EntitySet<Product> 类型在 Supplier 类中定义关系的“多”端，如下所示：

```
[Table(Name = "Suppliers")]
public class Supplier
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int SupplierID { get; set; }
    ...
    private EntitySet<Product> products = null;
    [Association(Storage = "products", OtherKey = "SupplierID", ThisKey = "SupplierID")]
    public EntitySet<Product> Products
    {
        get { return this.products; }
        set { this.products.Assign(value); }
    }
}
```

提示 惯例是为实体类及其属性的名称使用单数名词。此规则的例外是 EntitySet<TEntity> 属性通常采用复数形式，因为它们表示集合而非单个实体。

这次，请注意 Association 特性的 Storage 参数指定了私有 EntitySet<Product> 字段。EntitySet<TEntity> 对象保存对实体的引用集合。公共 Products 属性的 get 访问器返回此集合。set 访问器使用 EntitySet<Product> 类的 Assign 方法来填充此集合。

因此，通过使用 EntityRef<TEntity> 和 EntitySet<TEntity> 类型，你可以定义可以建模一对多关系的属性，但如何实际用数据填充这些属性呢？答案是，当 LINQ to SQL 获取数据时，它会为你填充这些属性。以下代码创建 Table<Product> 类的实例，并发出 LINQ to SQL 查询以获取所有产品的详细信息。此代码与你之前看到的第一个 LINQ to SQL 示例类似。区别在于显示数据的 foreach 循环。

```
DataContext db = new DataContext(...);
Table<Product> products = db.GetTable<Product>();
var productsAndSuppliers = from p in products
                           select p;
foreach (var product in productsAndSuppliers)
{
    Console.WriteLine("{0} supplied by {1}",
        product.ProductName, product.Supplier.CompanyName);
}
```

Console.WriteLine 语句与之前一样读取产品实体中 ProductName 属性的值，但它还会访问 Supplier 实体并显示该实体中的 CompanyName 属性。如果你运行此代码，输出如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_587_0.png)

当代码获取每个供应商实体时，LINQ to SQL 会执行第二个延迟查询以检索该产品的供应商详细信息，从而根据 Product 实体类中该属性的 Association 特性所指定的关系来填充 Supplier 属性。

当你将 Product 和 Supplier 实体定义为一对多关系时，如果在 Table<Supplier> 集合上执行 LINQ to SQL 查询，则适用类似的逻辑，如下所示：

```
DataContext db = new DataContext(...);
Table<Supplier> suppliers = db.GetTable<Supplier>();
var suppliersAndProducts = from s in suppliers
                           select s;
foreach (var supplier in suppliersAndProducts)
{
    Console.WriteLine("Supplier name: {0}", supplier.CompanyName);
    Console.WriteLine("Products supplied:");
    foreach (var product in supplier.Products)
    {
        Console.WriteLine("\t{0}", product.ProductName);
    }
    Console.WriteLine();
}
```

在此示例中，当 foreach 循环获取一个供应商时，它会运行第二个查询（同样是延迟的）以检索该供应商的所有产品并填充 Products 属性。不过，这次该属性是一个集合（EntitySet<Product>），因此你可以编写一个嵌套

