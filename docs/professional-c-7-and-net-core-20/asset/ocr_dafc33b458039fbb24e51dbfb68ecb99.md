The invocation of AddMvc includes services needed for Razor Pages. Razor can also be configured by using the AddRazorPages and AddRazorPagesOptions methods. By default, Razor Pages are searched for in the Pages folder and subfolders. For example, if you're accessing the URL /Hello, the page Pages/Hello.cshtml is searched. With the URL /Admin/User, the page Pages/Admin/User.cshtml is expected. If these pages are not found, search continues in the Views/Shared folder. When you set the property PageViewLocationFormats with the method AddRazorOptions, this behavior can be changed. Just by changing the folder format to a different folder, the AddRazorPagesOptions method can be used to set the RootDirectory property of the RazorPagesOptions.

# Implementing Data Access

The sample application will read and write from a database using EF Core. This is similar to what you've already seen before, thus it doesn't need specific explanations. The Book and BooksContext classes are created in the model directory to demonstrate you can use the same service-based code from ASP.NET Core MVC and Razor Pages.

The book class from the following code snippet defines the model for the data to read and write (code file RazorPagesSample/Models/Book.cs):

```
```csharp
public class Book
{
    public int BookId { get; set; }

    [StringLength(50)]
    public string Title { get; set; }

    [StringLength(20)]
    public string Publisher { get; set; }
}
```
```

The BooksContext class maps the Book type to the Books table and is implemented to be used with dependency injection (code file RazorPagesSample/Models/BooksContext.cs):

```
```csharp
public class BooksContext : DbContext
{
    public BooksContext(DbContextOptions<BooksContext> options)
        : base(options) { }

    public DbSet<Book> Books { get; set; }
}
```
```

The BooksContext class is now registered with the dependency injection container using the AddDbContext extension method (code file RazorPagesSample/Startup.cs):

```
```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();
    services.AddDbContext<BooksContext>(options =>
        options.UseSqlServer(
            Configuration.GetConnectionString("BooksConnection")));
}
```
```

What's left for the database management is to define the connection string (configuration file RazorPagesSample/appsettings.json):

```
```json
{
    "ConnectionStrings": {
        "BooksConnection": "server=(localdb)\\mssqllocaldb;database=RazorBooks;trusted_connection=true"
    }
}
```
```