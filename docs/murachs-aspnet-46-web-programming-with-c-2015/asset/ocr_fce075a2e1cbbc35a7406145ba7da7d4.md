# # An introduction to object data sources

The following topics introduce you to object data sources, ADO.NET, and the 3-layer architecture that they let you implement.

# ## How 3-layer applications work in ASP.NET

Today, a best practice for web development is to use a 3-layer architecture that separates the presentation, business rules, and data access components of the application. The presentation layer includes the web pages that define the user interface. The middle layer includes the classes that manage the data access for those pages, and it may also include classes that implement business rules such as data validation requirements and discount policies. The database layer consists of the database itself.

In this chapter, you’ll learn how to use object data sources to implement the 3-layer architecture. Figure 17-1 shows how this works. Here, you can see that the ObjectDataSource control serves as an interface between the data-bound controls in the presentation layer and the data access classes in the middle layer.

When you use an ObjectDataSource control, you must create a data access class to handle the data access for the control. This class provides at least one method that retrieves data from the database and returns it in a form that the ObjectDataSource control can handle. It can also provide methods to insert, update, and delete data. The data access class should be placed in the application’s Model folder.

When you code a data access class, you can use any techniques you want to access the database. In this chapter, for example, you’ll see data access classes that use ADO.NET. Then, in the next chapter, you’ll see data access classes that use the Entity Framework. These classes can be used to work with data in a SQL Server database, in other types of databases such as Oracle or MySQL, or in other sources such as XML or plain text files.

If you have already developed data access classes for the database used by your application, you may be able to use those classes with an object data source. Often, though, it’s better to develop the data access classes specifically for the ObjectDataSource controls that you’re going to use. That way, you can design each class so it works as efficiently as possible.

Incidentally, Microsoft uses both the term business object class and the term data object class to refer to a class that provides data access for an object data source. Both this chapter and the next one, though, use the term data access class for this type of class. This is partly because the term makes it clear what the class does, and partly because some of the examples use static methods to provide the data access functions, which means an object is never instantiated from the class.

Also, you may be accustomed to using the term 3-tier architecture for the 3-layer architecture that’s described in figure 17-1. Because some people use 3-tier to refer to an architecture that puts the three layers on three different physical devices, though, this chapter uses the term 3-layer. Although you could put each of the three layers on three separate devices, you don’t have to.