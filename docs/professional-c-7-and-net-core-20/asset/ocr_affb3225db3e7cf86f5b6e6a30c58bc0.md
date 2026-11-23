The method ConfigureServices registers the needed services in the Microsoft.Extensions.DependencyInjection container and configures logging to write to the console (code file Async/BookServiceClientApp/Program.cs):

```
public static void ConfigureServices()
{
    var services = new ServiceCollection();
    services.AddSingleton<BookChapterClientService>();
    services.AddSingleton<BookChapterClientService>();
    services.AddTransient<SampleRequest>();
    services.AddLogging(logger =>
    {
        logger.AddConsole();
    });

    ApplicationServices = services.BuildServiceProvider();
}

public static IServiceProvider ApplicationServices { get; private set; }
```

The class SampleRequest implements all the sample methods to invoke the methods of the BookChapterClientService. In the constructor, the IUrlService and the BookChapterClientService are injected (code file Async/BookServiceClientApp/SampleRequest.cs):

```
public class SampleRequest
{
    private readonly IUrlService _urlService;
    private readonly BookChapterClientService _client;
    public SampleRequest(IUrlService urlService,
        BookChapterClientService client)
    {
        _urlService = urlService ?
            throw new ArgumentNullException(nameof(urlService));
        _client = client ?? throw new ArgumentNullException(nameof(client));
    }
    //...
}
```

The method ReadChaptersAsync invokes the GetAllAsync method from the BookChapterClient to retrieve all chapters and shows the titles of the chapters on the console (code file Async/BookServiceClientApp/SampleRequest.cs):

```
public async Task ReadChaptersAsync()
{
    Console.WriteLine(nameof(ReadChaptersAsync));
    IEnumerable<BookChapter> chapters =
        await _client.GetAllAsync(_urlService.BooksApi);
    foreach (BookChapter chapter in chapters)
    {
        Console.WriteLine(chapter.Title);
    }
    Console.WriteLine();
}
```

When you run the application (starting both the service and the client app), the ReadChaptersAsync method shows the OK status code and the titles from the chapters:

```
ReadChaptersAsync
info: BookServiceClientApp.Services.BookChapterClientService[0]
      HTTP GET http://localhost:5000/api/books status from GET OK
.NET Core 6
Core CLR Architectures
Objects and Types
Object-Oriented Programming with C#
```