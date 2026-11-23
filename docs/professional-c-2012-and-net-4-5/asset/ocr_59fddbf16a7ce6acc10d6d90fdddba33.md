> NOTE Rather than create entity types and the data context manually, you can use a T4 template to generate the code. Meanwhile, code-generation items exist for various scenarios. You just have to select the context menu Add Code Generation Item... from the EDM designer and select between Entity Objects, Self-Tracking Entities, and the DbContext generator.

# Queries and Updates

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

# USING THE CODE FIRST PROGRAMMING MODEL

The Entity Framework 5.0 offers another scenario to map objects to the database. With Code First there's no mapping definition consisting of CSDL, SSDL, and MSL at all. A convention-based mapping can be used. Code First uses convention based programming similar to ASP.NET MVC. With convention-based programming, conventions are used before configuration. For example, instead of using attributes or a configuration file to define a primary key, a property just needs to be named with Id, or the name needs to end with Id, e.g. BookId. Such a property automatically maps to a primary key.

This section discusses defining entity types for Code First, creating an object context, and customizing the created database mapping.

# Defining Entity Types

For this example, two entity types are defined, Menu and MenuCard as shown in Figure 33-7. A menu is associated with one MenuCard, and a MenuCard contains references to all menus within the card.

The definition of the Menu class is shown in the following code snippet (code file CodeFirst/Program.cs). There's no specific mapping to database keys or any other

![](bbox=[0.55, 0.81, 0.9, 0.95])