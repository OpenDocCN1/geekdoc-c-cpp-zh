
```csharp
EntityDataReader reader = command.ExecuteReader(
    CommandBehavior.CloseConnection | CommandBehavior.SequentialAccess);
while (reader.Read())
{
    Console.WriteLine("{0}, {1}", reader["Title"], reader["Publisher"]);
}
reader.Close();
```

code snippet BooksDemo/Program.cs

The code is done in the same way as in Chapter 30. The only real difference is the connection string and the Entity SQL statements; that's why we look at these now.

## Connection String

With the earlier code snippet, the connection string is read from the configuration file. The connection string is required for EDM and is different from the normal ADO.NET connection string because mapping information is required. The mapping is defined with the keyword metadata. metadata requires three things: a delimited list of mapping files, Provider for the invariant provider name to access the data source, and a Provider connection string to assign the provider-dependent connection string.

The delimited list of mapping files references the files BooksModel.csdl, BooksModel.ssdl, and BooksModel.msl, which are contained within resources in the assembly as defined by the res:// prefix. Within Visual Studio, the designer uses just one file, BooksModel.edmx, which contains CSDL, SSDL, and MSL. Setting the property Custom Tool to EntityModelCodeGenerator creates three files that are contained within resources.

Within the connectionString setting you can find the connection string to the database with the connection string setting. This part is the same as a simple ADO.NET connection string and depends on the provider that is set with the provider setting:

```xml
<connectionStrings>
  <add name="BooksEntities"
       connectionString="metadata=res://*/BooksModel.csdl|res://*/BooksModel.ssdl|
               res://*/BooksModel.msl;provider=System.Data.SqlClient;
               provider connection string=&quot;Data Source=(local);Initial Catalog=Books;
               Integrated Security=True;Pooling=False;MultipleActiveResultSets=True&quot;"
       providerName="System.Data.EntityClient" />
</connectionStrings>
```

> With the connection string you can also specify CSDL, SSDL, and MSL files that are not contained as a resource in the assembly. This is useful if you want to change the content of these files after deployment of the project.

## Entity SQL

For querying data with the Entity Client, Entity SQL is used. Entity SQL enhances T-SQL by adding types. This syntax doesn't require joins because associations of entities can be used instead.

Here, just a few syntax options are shown that help you start with Entity SQL. In the MSDN documentation you can find the complete reference.

The previous example showed how Entity SQL uses definitions from the CSDL in the EntityContainer and EntitySet — for example, BooksEntities.Books to get all the books from the table Books because the Books EntitySet maps to the Books EntitySet in the SSDL.

Instead of retrieving all columns, you can also use the Property elements of an EntityType. This might look very similar to the T-SQL queries used in the previous chapter:

```
command.CommandText = "SELECT Books.Title, Books.Publisher FROM " +
"BooksEntities.Books";
```

![](img/70ec1e507fa16a933b9a183760a019c9_929_0.png)

There's no SELECT * with Entity SQL. All the columns were retrieved earlier by requesting the EntitySet. Using SELECT VALUE you can also get all the columns, as is shown in the next snippet. It also uses a filter with WHERE that only gets specific publishers with the query. Pay attention that the CommandText specifies the parameter with the @ character — however, the parameter that is added to the Parameters collection does not use the @ character to write a value to the same parameter:

```
command.CommandText = "SELECT VALUE it FROM BooksEntities.Books AS it WHERE " +
"it.Publisher = @Publisher";
command.Parameters.AddWithValue("Publisher", "Wrox Press");
```

## ENTITIES

Entity classes that are created with the designer and are created by CSDL typically derive from the base class EntityObject, as shown with the Book class in the code that follows.

The Book class derives from the base class EntityObject and defines properties for its data such as Title and Publisher. The set accessors of these properties fire change information in two different ways. One way is by invoking the methods ReportPropertyChanging() and ReportPropertyChanged() of the base class EntityObject. Invoking these methods uses the INotifyPropertyChanging and INotifyPropertyChanged interfaces to inform every client that registers with the events about these interfaces.

The other way is by using partial methods such as OnTitleChanging() and OnTitleChanged() that have no implementation by default, but can be implemented in custom extensions of this class. The Authors property uses the RelationshipManager class to return the Books for an author:

```csharp
[EdmEntityTypeAttribute(NamespaceName="BooksModel", Name="Book")]
[Serializable()]
[DataContractAttribute(IsReference=true)]
public partial class Book : EntityObject
{
    public static Book CreateBook(int id, string title, string publisher)
    {
        Book book = new Book();
        book.Id = id;
        book.Title = title;
        book.Publisher = publisher;
        return book;
    }
}

[EdmScalarPropertyAttribute(EntityKeyProperty=true, IsNullable=false)]
[DataMemberAttribute()]
public int Id
{
    get
    {
        return _id;
    }
    set
    {
        if (_Id != value)
        {
            OnIdChanging(value);
            ReportPropertyChanging("Id");
            _Id = StructuralObject.SetValidValue(value);
            ReportPropertyChanged("Id");
            OnIdChanged();
        }
    }
}
private int _Id;
partial void OnIdChanging(int value);
partial void OnIdChanged();

[EdmScalarPropertyAttribute(EntityKeyProperty=false, IsNullable=false)]
[DataMemberAttribute()]
public string Title
{
    get
    {
        return _Title;
    }
    set
    {
        OnTitleChanging(value);
        ReportPropertyChanging("Title");
        _Title = StructuralObject.SetValidValue(value, false);
        ReportPropertyChanged("Title");
        OnTitleChanged();
    }
}
private string _Title;
partial void OnTitleChanging(string value);
partial void OnTitleChanged();

[EdmScalarPropertyAttribute(EntityKeyProperty=false, IsNullable=false)]
[DataMemberAttribute()]
public string Publisher
{
    get
    {
        return _Publisher;
    }
    set
    {
        OnPublisherChanging(value);
        ReportPropertyChanging("Publisher");
        _Publisher = StructuralObject.SetValidValue(value, false);
        ReportPropertyChanged("Publisher");
        OnPublisherChanged();
    }
}
private string _Publisher;
partial void OnPublisherChanging(string value);
partial void OnPublisherChanged();

[EdmScalarPropertyAttribute(EntityKeyProperty=false, IsNullable=true)]
[DataMemberAttribute()]
public string Isbn
{
    get
    {
        return _Isbn;
    }
    set
    {
        OnIsbnChanging(value);
        ReportPropertyChanging("Isbn");
        _Isbn = StructuralObject.SetValidValue(value, true);
        ReportPropertyChanged("Isbn");
        OnIsbnChanged();
    }
}
private string _Isbn;
partial void OnIsbnChanging(string value);
partial void OnIsbnChanged();

[XmlIgnoreAttribute()]
[SoapIgnoreAttribute()]
[DataMemberAttribute()]
[EdmRelationshipNavigationPropertyAttribute("BooksModel", "BooksAuthors", "Authors")]
public EntityCollection<Author> Authors
{
    get
    {
        return ((IEntityWithRelationships)this).RelationshipManager.
            GetRelatedCollection<Author>("BooksModel.BooksAuthors", "Authors");
    }
    set
    {
        if ((value != null))
        {
            ((IEntityWithRelationships)this).RelationshipManager.
                InitializeRelatedCollection<Author>("BooksModel.BooksAuthors",
                "Authors", value);
        }
    }
}
```

code snippet Books/Demo/BooksModel.Designer.cs

The classes and interfaces important in regard to entity classes are explained in the following table.

With the exception of INotifyPropertyChanging and INotifyPropertyChanged, the types are defined in the namespace System.Data.Objects.DataClasses.

| CLASS OR INTERFACE | DESCRIPTION |
|---|---|
| StructuralObject | StructuralObject is the base class of the classes EntityObject and ComplexObject. This class implements the interfaces INotifyPropertyChanging and INotifyPropertyChanged. |
| INotifyPropertyChanging INotifyPropertyChanged | These interfaces define the PropertyChanging and PropertyChanged events to allow subscribing to information when the state of the object changes. Different from the other classes and interfaces here, these interfaces are defined in the namespaces System.ComponentModel. |
| EntityObject | This class derives from StructuralObject and implements the interfaces IEntityWithKey, IEntityWithChangeTracker, and IEntityWithRelationships. EntityObject is a commonly used base class for objects mapped to database tables that contain a key and relationships to other objects. |
| ComplexObject | This class can be used as a base class for entity objects that do not have a key. It derives from StructuralObject but does not implement other interfaces as the EntityObject class does. |
