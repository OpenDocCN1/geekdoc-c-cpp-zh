```
public int BookId { get; set; }
public string Title { get; set; }
public string Publisher { get; set; }
}
```

The class BooksContext manages the connection to the database and maps the Book type to the Books table (code file EFcoreSample/EFCoreSample/BooksContext.cs):

```
public class BooksContext : DbContext
{
    public BooksContext(DbContextOptions<BooksContext> options)
        : base(options) { }

    public DbSet<Book> Books { get; set; }
}
```

And finally, the class BooksService uses the BooksContext via dependency injection and defines the method GetTopBooksByPublisher. This method should be tested to only return 10 books (code file EFcoreSample/EFCoreSample/BooksService.cs):

```
public class BooksService
{
    private readonly BooksContext _booksContext;

    private BooksService(BooksContext booksContext)
    {
        _booksContext = booksContext;
    }

    public IEnumerable<Book> GetTopBooksByPublisher(string publisher)
    {
        if (publisher == null) throw new ArgumentNullException(nameof(publisher));

        return _booksContext.Books
            .Where(b => b.Publisher == publisher)
            .Take(10)
            .ToList();
    }
}
```

For unit testing, an xUnit project is created. For using the EF Core in-memory provider, the NuGet package Microsoft.EntityFrameworkCore.InMemory is added in addition to the EFCoreSample project.

Now, you can use the DbContextOptionsBuilder to create options with the in-memory database. UseInMemoryDatabase is an extension method from the package Microsoft.EntityFrameworkCore.InMemory to add the EF Core in-memory provider. In the InitContext method, 1000 book objects are created and saved into the object list of the context to be ready to be used by the unit test (code file EFcoreSample/EFCoreSample.Tests/BooksServiceTest.cs):

```
public class BooksServiceTest : IDisposable
{
    private BooksContext _booksContext;

    private const string PublisherName = "A Publisher";

    public BooksServiceTest()
    {
        InitContext();
    }

    private void InitContext()
    {
        var builder = new DbContextOptionsBuilder<BooksContext>()
            .UseInMemoryDatabase("BooksDB");
        _booksContext = new BooksContext(builder.Options);
    }
}
```