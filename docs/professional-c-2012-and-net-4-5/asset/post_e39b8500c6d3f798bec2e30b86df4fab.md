
None. The value Fixed means that the property is validated at write time to confirm that the value was not changed in the meantime. None, which is the default, ignores any change. If some properties are configured to the Fixed mode, and data changed between reading and writing the entity objects, an OptimisticConcurrencyException occurs.
You can deal with this exception by invoking the Refresh method to read the actual information from the database into the object context. This method accepts two refresh modes configured by a RefreshMode enumeration value: ClientWins or StoreWins. StoreWins means that the actual information is taken from the database and set to the current values of the entity objects. ClientWins means that the database information is set to the original values of the entity objects, and thus the database values will be overwritten with the next SaveChanges. The second parameter of the Refresh method is either a collection of entity objects or a single entity object. You can specify the refresh behavior by entity (code file FormulaDemo/Program.cs):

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

## USING POCO OBJECTS

If you do not want to derive the entity classes from the base class EntityObject—for example, if you have an existing library with your own POCO (Plain Old CLR Objects) classes—you can use these classes as well. Another scenario for using POCO objects is if you want to send the objects directly across a WCF service.

The sample application that makes use of POCO objects is the same database used previously, which includes the Books, Authors, and BooksAuthors tables. The EDM is created as before. However, now the designer property Code Generation Strategy is changed from Default to None. This way, instead of creating entity objects that derive from the EntityObject base class, no code is generated at all.

## Defining Entity Types

Now entity objects can be created manually as shown in the following code snippet (code file POCOdemo/Book.cs). The entity objects just need simple properties to map scalar properties from the CSDL definition. To map navigation properties, properties of ICollection<T> are used. The object behind the navigation property is of type HashSet<T>:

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

> NOTE A HashSet<T> contains a list of distinct elements that is unordered. The HashSet<T> class is covered in Chapter 10, “Collections.”

The Author type is implemented similarly to the Book type (code file POCO Demo/Author.cs):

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

The navigation properties are implemented as virtual properties. This way, the DbContext creates a proxy that derives from the entity type to be used, instead of directly using the entity types. This makes features, such as lazy loading of navigation properties, possible. If the navigation properties are not declared virtual, a proxy type is not created, and the entity types are used directly.

> NOTE If you have existing entity objects that should be used, and the property names don't match the column names in the database, you just need to change the CSDL information with the mapping.

## Creating the Data Context

Creating POCO objects manually, the context is not created automatically as well. However, it’s an easy task to do. Books.Entities derives from the base class DbContext and defines properties for all the mapped types of type DbSet<T>. In earlier examples we’ve just used ObjectContext and ObjectSet<T> instead of DbContext and DbSet<T>. DbContext and DbSet<T> are wrappers of the other types and make dealing with context and set easier (code file POCO Demo/BooksEntities.cs):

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

> NOTE Rather than create entity types and the data context manually, you can use a T4 template to generate the code. Meanwhile, code-generation items exist for various scenarios. You just have to select the context menu Add Code Generation Item... from the EDM designer and select between Entity Objects, Self-Tracking Entities, and the DbContext generator.

## Queries and Updates

Now you can use the context and entity types in the same way as before. LINQ queries can be used to retrieve data; properties of entity objects are filled by the name; and it's also possible to make some changes and save them to the database (code file POCODemo/Program.cs):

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

> NOTE Using a proxy to your generated entity types, you should create objects by using the Create method of the DbSet<T>. This way, a proxy is created that derives from your class, and a reference to the proxy is returned. Otherwise, injection of a proxy wouldn't be possible.

## USING THE CODE FIRST PROGRAMMING MODEL

The Entity Framework 5.0 offers another scenario to map objects to the database. With Code First there's no mapping definition consisting of CSDL, SSDL, and MSL at all. A convention-based mapping can be used. Code First uses convention based programming similar to ASP.NET MVC. With convention-based programming, conventions are used before configuration. For example, instead of using attributes or a configuration file to define a primary key, a property just needs to be named with Id, or the name needs to end with Id, e.g. BookId. Such a property automatically maps to a primary key.

This section discusses defining entity types for Code First, creating an object context, and customizing the created database mapping.

## Defining Entity Types

For this example, two entity types are defined, Menu and MenuCard as shown in Figure 33-7. A menu is associated with one MenuCard, and a MenuCard contains references to all menus within the card.

The definition of the Menu class is shown in the following code snippet (code file CodeFirst/Program.cs). There's no specific mapping to database keys or any other database-specific definition. It's just a convention. Because one property has the name Id, a primary key is created from this property. Naming the property MenuId would work as well. The MenuCard property is of type MenuCard. This is going to be a relationship.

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

The MenuCard class looks very similar and has a Menu property that enables access to Menu objects associated with the MenuCard (code file CodeFirst/MenuCard.cs):

```
public class MenuCard
{
    public int Id { get; set; }
    public string Text { get; set; }
    public virtual ICollection<Menu> Menus { get; set; }
}
```

## Creating the Data Context

Now a data context is needed. The MenuContext derives from the base class DbContext and defines properties for the tables in the same way shown earlier with POCO objects (code file CodeFirst/MenuContext.cs):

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

## Creating the Database and Storing Entities

Now, the data context can be used. The following example (code file CodeFirst/Program.cs) adds objects: one MenuCard and two menu entries. Then the SaveChanges method of the DbContext is called to write the entries to the database:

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
