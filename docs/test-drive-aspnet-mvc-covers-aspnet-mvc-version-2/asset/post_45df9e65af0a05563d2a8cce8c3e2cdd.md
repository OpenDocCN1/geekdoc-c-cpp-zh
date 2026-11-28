
tell NHibernate that our mapping files are all in the same assembly as NHibernateConfiguration. Fluent NHibernate will load all the class maps into the configuration, instead of manually adding a line to a configuration file each time we create a new mapping. This is a similar technique to what we'll use when we introduce how to register controllers and repositories with Windsor Container in Section 9.2, Using Inversion of Control with the IControllerFactory, on page 192.

NHibernateConfiguration will be used by both test and production code, but before we can initialize a useful SessionFactory, we'll need to map some classes to the database.

## 8.3 Mapping with Fluent NHibernate

For an ORM to do its job, it needs instructions on how your objects map to database tables. The simplest way to do this is automapping. Automapping can be configured to look for specific namespaces so that only your actual model classes are mapped. This prevents controller classes, for example, from being mapped to the database. Automapping works by matching .NET data types to the equivalent data type for the database. For example, the .NET Integer Int32 would translate to the Int data type in SQL Server. Adding automapping to your Fluent NHibernate configuration is as simple as appending the following code to your FluentNHibernate() in NHibernateConfiguration:

```
Download persistingModels/NHibernateConfig.cs
var model = AutoMap.AddFromAssemblyOf<NHibernateConfiguration>()
    .Where(t => t.Namespace == "GetOrganized.Models");

var configuration = Fluently.Configure()
    .Database(DatabaseConfig)
    .Mappings(m => m.AutoMappings.Add(model));

configuration.BuildSessionFactory();
```

However, automapping will take you only so far, such as when you need to specify specific relationships and data types. That is why we'll be working with class maps. Traditionally these maps exist as XML files, one for each class. Our Todo class would have an embedded XML file called Todo-mapping.xml. Fluent NHibernate lets us map classes using C# classes by inheriting the class ClassMap. Using C# classes to map makes it easier to check for syntax errors and also makes navigating the class map files easier.

We're going to store all our maps in the directory Persistence/ClassMaps.

Let's map Todo using Fluent NHibernate:

```
using FluentNHibernate.Mapping;
using GetOrganized.Models;

namespace GetOrganized.Persistence.ClassMaps
{
    public class TodoMap : ClassMap<Todo>
    {
        public TodoMap()
        {
            Id(x => x.Title);
            Map(x => x.Completed);
            Map(x => x.Outcome);
            References(x => x.Topic).ForeignKey().Not.LazyLoad();
        }
    }
}
```

The class inherits from ClassMap and uses Todo as the generic type. The object to database mapping happens in the constructor of TodoMap. On line 10, we map the Title as the primary key using the Id(). The other fields are mapped on line 11 using the Map() method. We can also specify how long we want that string to be in the database by adding Map(x => x.Outcome).Length(250), where Outcome will now be an nvarchar(250) column in the database.

When it comes to referencing another type like Topic where we have a many-to-one relationship, we use the method References() on line 13. We also add the method ForeignKey() to ensure that our database schema generates an actual foreign key constraint.

The Not.LazyLoad() lets NHibernate know that it should completely load the Topic associated with each Todo. The default behavior of NHibernate, like most ORMs, is to load objects lazily—that is, to only bring back the first layer of information. Details of objects like topic are only fetched as needed. This prevents performance problems with the underlying database pulling too much information when it's not required. This will come in handy in Section 10.2, Listing Models as XML, on page 216 when we need to serialize this object as XML.

Now it's your turn. To finish this project, we need a topicMap; go ahead and create one. If you get stuck, the complete solution is in the downloadable code in the GetOrganizedFinal/ folder when you unzip it.

As you've seen, Fluent NHibernate makes mapping easy. You'll learn about other relationships such as many-to-one and many-to-many in Section 8.7, Additional ORM Data Relationships, on page 186. For now, we can move onto test-driving our first repository.

## 8.4 Creating and Reading Records

We want GetOrganized's create, read, update, and delete functions to now work with the database. This means test-driving the TodoRepository. The first test will be to read a Todo out of the database. However, if there is nothing in there to begin with, what are we going to read? If we start by testing the create function, how can we verify that our creation worked without reading that data back out again? Because we can't test one without the other, we'll have to test the read and create together.

Since we'll be creating a repository for each model, it would be a good idea to put the configuration and setup of the NHibernate's ISession in one place. We'll create a base class test fixture, RepositoryTestBase, that all of our repository test fixtures inherit from:

```
public class RepositoryTestBase
{
    protected ISession session;

    [SetUp]
    public void setup()
    {
        NHibernateConfiguration.Init(
            MsSqlConfiguration.MsSql2005.ConnectionString(
                builder =>
                builder.Server("localhost").
                Database("test_GetOrganized").
                TrustedConnection()),
            RebuildDatabase());

        session = NHibernateConfiguration.CreateAndOpenSession();
    }

    [TearDown]
    public void teardown()
    {
        if (session != null) session.Dispose();
    }

    private Action<Configuration> RebuildDatabase()
    {
        return config => new SchemaExport(config).Create(false, true);
    }
}
```

On line 8, we specify the test database we created back in Section 8.2, *Configuring NHibernate Fluently*, on page 175. If you have a lot of persistence tests and are finding things are running too slow, you might consider connecting to an in-memory database like SQLite. To connect to SQLite, just use the following code instead in your database section:

```
SQLiteConfiguration.Standard.InMemory()
```

To get SQLite to work, you'll need to download the .NET drivers,⁴ but note that the SchemaExport is currently not working properly. On line 16, we make sure that a new ISession is available for each test. In the configuration, we also specify that we want to wipe out the database and use the latest schema (based on our class maps) on line 27. The method Create(bool createScript, bool dropExistingSchema) on the SchemaExport performs this for us. If you wanted the Data Definition Language (DDL) from NHibernate, you can specify the first parameter, bool createScript, to be **true**.

We need to take care to clean up the session on line 22 by calling Dispose() if it hasn't been called already. We do this explicitly to free up connections to the database. Whenever external resources such as database connections are being used, practice good housekeeping, and ensure they are being recycled.

Now we'll move onto our TodoRepositoryTest, which inherits from our RepositoryTestBase.

![](img/320cd084e0bdaf97366e27906718bb67_168_0.png)

```
[TestFixture]
public class TodoRepositoryTest : RepositoryTestBase
{
    private TodoRepository repository;
}

[SetUp]
public void Setup()
{
    //remove this call to setup once ReSharper
    //unit test runner supports NUnit 2.5
    setup();
    repository = new TodoRepository(session);
}

[Test]
public void Should_Create_And_Read()
{
    Todo todo = CreateTodo();
    var actual = (IList) repository.GetAll();
    Assert.Contains(todo, actual);
    Assert.AreEqual(1, actual.Count);
}
private Todo CreateTodo()
{
    var todo = new Todo {Title = "Build Repositories",
        Outcome = "Database is working"};
    repository.SaveOrUpdate(todo);
    session.Flush();
    return todo;
}
```

On line 12, we create our TodoRepository with an NHibernate ISession in the setup portion of the test fixture. This ensures we’ll get a new repository to test against in every test. When it comes to our create and read test, the first thing we do is perform the create Todo on line 28. We’ve extracted this into a private method called CreateTodo() because every one of our tests, including edit and delete, will need some data to validate that these operations work. Notice how the name of the method is SaveOrUpdate(), because NHibernate will determine this for us based on the mapping we’ve set up already.

Once the Todo is created, we need to force a connection to the database with the Flush() method on the session. NHibernate knows that it’s costly to connect to the database and so tries to minimize the number of times it does this. One way to guarantee that a call is made to the database is to invoke Flush() in our code. For tests this is OK because we’re simulating multiple requests, but for most cases of our production code, we can leave this up to NHibernate to decide when to call out to the database.

With the Todo created, we can now perform our read operation on line 19. This is the second method, GetAll(), that we’ll need to work on to get this test to pass. We’ll assert that the actual Todo is in the collection and that there is only one item in the collection. To get this test passing, we’re going to need to create a base repository class as well as the actual TodoRepository because we don’t want to repeat the same CRUD over and over again. Let’s get part of the test passing by creating the BaseRepository inside Persistence/Repositories in our Web project.
