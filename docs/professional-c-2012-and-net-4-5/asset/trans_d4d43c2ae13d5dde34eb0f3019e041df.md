

无。值 Fixed 表示在写入时验证属性，以确认值在此期间未被更改。None 是默认值，会忽略任何更改。如果某些属性配置为 Fixed 模式，并且在读取和写入实体对象之间数据发生了更改，则会发生 OptimisticConcurrencyException。
可以通过调用 Refresh 方法从数据库读取实际信息到对象上下文来处理此异常。该方法接受由 RefreshMode 枚举值配置的两种刷新模式：ClientWins 或 StoreWins。StoreWins 表示实际信息从数据库获取并设置为实体对象的当前值。ClientWins 表示数据库信息设置为实体对象的原始值，因此数据库值将在下一次 SaveChanges 时被覆盖。Refresh 方法的第二个参数可以是实体对象集合或单个实体对象。可以按实体指定刷新行为（代码文件 FormulaDemo/Program.cs）：

```
private static void changeInformation()
{
    //...
    int changes = 0;
    try
    {
        changes += data.SaveChanges();
    }
    catch (OptimisticConcurrencyException ex)
    {
        data.Refresh(RefreshMode.ClientWins, ex.StateEntries);
        changes += data.SaveChanges();
    }
    Console.WriteLine("{0} entities changed", changes);
    //...}
```

## 使用 POCO 对象

如果不希望将实体类派生自基类 EntityObject——例如，如果您有自己的 POCO（Plain Old CLR 对象）类的现有库——也可以使用这些类。使用 POCO 对象的另一种场景是，如果您希望直接通过 WCF 服务发送对象。

使用 POCO 对象的示例应用程序使用与之前相同的数据库，其中包括 Books、Authors 和 BooksAuthors 表。EDM 的创建方式与之前相同。但是，现在设计器属性 Code Generation Strategy 已从 Default 更改为 None。这样，不再创建派生自 EntityObject 基类的实体对象，而是根本不生成任何代码。

## 定义实体类型

现在可以按照以下代码片段手动创建实体对象（代码文件 POCOdemo/Book.cs）。实体对象只需要简单的属性来映射 CSDL 定义中的标量属性。要映射导航属性，使用 ICollection<T> 类型的属性。导航属性背后的对象类型为 HashSet<T>：

```
public class Book
{
    public Book()
    {
        this.Authors = new HashSet<Author>();
    }

    public int Id { get; set; }
    public string Title { get; set; }
    public string Publisher { get; set; }
    public string Isbn { get; set; }

    public virtual ICollection<Author> Authors { get; set; }
}
```

> 注意 HashSet<T> 包含一组无序的互不相同的元素。HashSet<T> 类在第 10 章“集合”中介绍。

Author 类型的实现方式与 Book 类型类似（代码文件 POCO Demo/Author.cs）：

```
public class Author
{
    public Author()
    {
        this.Books = new HashSet<Book>();
    }

    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }

    public virtual ICollection<Book> Books { get; set; }
}
```

导航属性实现为虚拟属性。这样，DbContext 会创建一个派生自要使用的实体类型的代理，而不是直接使用实体类型。这使得诸如导航属性惰性加载等功能成为可能。如果未将导航属性声明为 virtual，则不会创建代理类型，而是直接使用实体类型。

> 注意 如果您有应使用的现有实体对象，且属性名称与数据库中的列名不匹配，只需通过映射更改 CSDL 信息即可。

## 创建数据上下文

手动创建 POCO 对象时，上下文也不会自动创建。但是，这是一项容易完成的任务。Books.Entities 派生自基类 DbContext，并为所有映射的 DbSet<T> 类型定义属性。在之前的示例中，我们只是使用 ObjectContext 和 ObjectSet<T> 而不是 DbContext 和 DbSet<T>。DbContext 和 DbSet<T> 是其他类型的包装器，使处理上下文和集合更加容易（代码文件 POCO Demo/BooksEntities.cs）：

```
public class BooksEntities : DbContext
{
    public BooksEntities()
    : base("name=BooksEntities")
    {
    }

    public DbSet<Author> Authors { get; set; }
    public DbSet<Book> Books { get; set; }
}
```

> 注意 与其手动创建实体类型和数据上下文，不如使用 T4 模板生成代码。同时，针对各种场景都存在代码生成项。您只需从 EDM 设计器中选择上下文菜单“添加代码生成项...”，然后在“实体对象”、“自跟踪实体”和 DbContext 生成器之间进行选择即可。

## 查询和更新

现在可以以与之前相同的方式使用上下文和实体类型。可以使用 LINQ 查询检索数据；实体对象的属性按名称填充；还可以进行一些更改并将其保存到数据库（代码文件 POCODemo/Program.cs）：

```
using (BooksEntities data = new BooksEntities())
{
    var books = data.Books.Include("Authors");
    foreach (var b in books)
    {
        Console.WriteLine("{0} {1}", b.Title, b.Publisher);
        foreach (var a in b.Authors)
        {
            Console.WriteLine("\t{0} {1}", a.FirstName, a.LastName);
        }
    }
}
```

> 注意 使用生成的实体类型的代理时，应使用 DbSet<T> 的 Create 方法创建对象。这样，会创建一个派生自您的类的代理，并返回对代理的引用。否则，将无法注入代理。

## 使用 Code First 编程模型

Entity Framework 5.0 提供了另一种将对象映射到数据库的场景。使用 Code First 时，根本不存在由 CSDL、SSDL 和 MSL 组成的映射定义。可以使用基于约定的映射。Code First 使用类似于 ASP.NET MVC 的基于约定的编程。使用基于约定的编程时，约定优先于配置。例如，不使用特性或配置文件来定义主键，只需将属性命名为 Id，或让名称以 Id 结尾（例如 BookId）。此类属性会自动映射到主键。

本节讨论为 Code First 定义实体类型、创建对象上下文以及自定义创建的数据库映射。

## 定义实体类型

在本示例中，定义了两个实体类型，Menu 和 MenuCard，如图 33-7 所示。一个菜单关联一个 MenuCard，而 MenuCard 包含卡中所有菜单的引用。

Menu 类的定义如以下代码片段所示（代码文件 CodeFirst/Program.cs）。没有针对数据库键或任何其他数据库特定定义的特定映射。这只是一种约定。因为有一个名为 Id 的属性，所以从该属性创建主键。将属性命名为 MenuId 也同样可行。MenuCard 属性的类型为 MenuCard。这将是一种关系。

![](img/9fdff676649c44eb6299d9627f96c2c3_1051_0.png)

```
public class Menu
{
    public int Id { get; set; }
    public string Text { get; set; }
    public decimal Price { get; set; }
    public DateTime Day { get; set; }
    public MenuCard MenuCard { get; set; }
}
```

MenuCard 类非常相似，并具有一个 Menu 属性，该属性可用于访问与 MenuCard 关联的 Menu 对象（代码文件 CodeFirst/MenuCard.cs）：

```
public class MenuCard
{
    public int Id { get; set; }
    public string Text { get; set; }
    public virtual ICollection<Menu> Menus { get; set; }
}
```

## 创建数据上下文

现在需要一个数据上下文。MenuContext 派生自基类 DbContext，并以与之前使用 POCO 对象所示相同的方式为表定义属性（代码文件 CodeFirst/MenuContext.cs）：

```
public class MenuContext : DbContext
{
    public MenuContext()
    {
    }
    public DbSet<Menu> Menus { get; set; }
    public DbSet<MenuCard> MenuCards { get; set; }
}
```

## 创建数据库和存储实体

现在，可以使用数据上下文。以下示例（代码文件 CodeFirst/Program.cs）添加对象：一个 MenuCard 和两个菜单项。然后调用 DbContext 的 SaveChanges 方法将条目写入数据库：

```
using (var data = new MenuContext())
{
    MenuCard card = data.MenuCards.Create();
    card.Text = "Soups";
    data.MenuCards.Add(card);
}
Menu m = data.Menus.Create();
m.Text = "Baked Potato Soup";
m.Price = 4.80M;
m.Day = new DateTime(2012, 9, 20);
m.MenuCard = card;
data.Menus.Add(m);
Menu m2 = data.Menus.Create();
```

