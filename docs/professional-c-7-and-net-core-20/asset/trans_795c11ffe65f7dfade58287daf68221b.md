
Pages = 35
}
chapter = await client.PostAsync(Addresses.BooksApi, chapter);
Console.WriteLine($"Added chapter {chapter.Title} with id {chapter.Id}");
Console.WriteLine();
}

AddChapterAsync 方法的结果显示成功创建了对象：

```
AddChapterAsync
info added chapter ASP.NET Web API with id b490c5c1-F3f0-4a4d-a4e4-7436efdb04c9
info: BookServiceClientApp.Services.BookChapterClientService[0]
HttpClientService.ResetHandler: Hits from POST Created
info: BookServiceClientApp.Services.BookChapterClientService[0]
HttpClientService.PostAsync: added resource at
http://localhost:1079/api/BookChapters/b490c5c1-F3f0-4a4d-a4e4-7436efdb04c9
```

## 发送 PUT 请求

HTTP PUT 请求（用于更新记录）借助 HttpClient 方法 PutAsync 发送。PutAsync 需要将更新的内容作为第二个参数，并将包含标识符的服务 URL 作为第一个参数（代码文件 Async/BookServiceClientApp/Services/HttpClientService.cs）：

```
public async Task PutAsync(string requestUri, T item)
{
    if (requestUri is null) throw new ArgumentNullException(nameof(requestUri));
    if (item is null) throw new ArgumentNullException(nameof(item));
    if (_objectDisposed) throw new ObjectDisposedException(nameof(_httpClient));
    string json = JsonConvert.SerializeObject(item);
    HttpContent content = new StringContent(json, Encoding.UTF8,
        "application/json");
    HttpResponseMessage resp = await httpClient.PutAsync(requestUri, content);
    LogInformation($"Status from PUT {resp.StatusCode}");
    resp.EnsureSuccessStatusCode();
}
```

在 SampleRequest 类中，章节 .NET Application Architectures 被更新为不同的标题 .NET Applications and Tools（代码文件 Async/BookServiceClientApp/SampleRequest.cs）：

```
public async Task UpdateChapterAsync()
{
    Console.WriteLine(nameof(UpdateChapterAsync));
    var chapters = await _client.GetAllAsync(urlService.BooksApi);
    var chapter = chapters.SingleOrDefault(c => c.Title == ".NET Application Architectures");
    if (chapter is null)
    {
        chapter.Title = ".NET Applications and Tools";
        await _client.PutAsync(urlService.BooksApi + chapter.Id, chapter);
        Console.WriteLine($"Updated chapter {chapter.Title}");
    }
    Console.WriteLine();
}
```

UpdateChapterAsync 方法的控制台输出显示 HTTP NoContent 结果和更新后的章节标题：

```
UpdateChapterAsync
info: BookServiceClientApp.Services.BookChapterClientService[0]
HttpClientService.GetInternalAsync: status from GET OK
info: BookServiceClientApp.Services.BookChapterClientService[0]
HttpClientService.PutAsync: status from PUT NoContent
updated chapter .NET Applications and Tools
```

## 发送 DELETE 请求

示例客户端中显示的最后一个请求是 HTTP DELETE 请求。在调用 HttpClient 类的 GetAsync、PostAsync 和 PutAsync 之后，格式显然是 DeleteAsync。此代码片段显示，DeleteAsync 方法只需要一个 URI 参数来标识要删除的对象（代码文件 Async/BookServiceClientApp/Services/HttpClientService.cs）：

```
public async Task DeleteAsync(string requestUri)
{
    if (requestUri is null) throw new ArgumentNullException(nameof(requestUri));
    if (_objectDisposed) throw new ObjectDisposedException(nameof(_httpClient));

    HttpResponseMessage resp = await _httpClient.DeleteAsync(requestUri);
    LogInformation($"Status from DELETE {resp.StatusCode}");
    resp.EnsureSuccessStatusCode();
}
```

SampleRequest 类定义了 RemoveChapterAsync 方法（代码文件 Async/BookServiceClientApp/SampleRequest.cs）：

```
public async Task RemoveChapterAsync()
{
    Console.WriteLine(nameof(RemoveChapterAsync));
    var chapters = await _client.GetAllAsync(_urlService.BooksApi);
    var chapter = chapters.SingleOrDefault(
        c => c.Title == "Windows Communication Foundation");
    if (chapter != null)
    {
        await client.DeleteAsync(_urlService.BooksApi + chapter.Id);
        Console.WriteLine($"removed chapter {chapter.Title}");
    }
    Console.WriteLine();
}
```

运行应用程序时，RemoveChapterAsync 方法首先显示 HTTP GET 方法的状态，因为首先会执行 GET 请求来检索所有章节，然后是删除 Windows Communication Foundation 章节的成功 DELETE 请求：

```
RemoveChapterAsync
info: BookServiceClientApp.Services.BookChapterClientService[0]
    HttpClientService.GetAsync: status from GET OK
info: BookServiceClientApp.Services.BookChapterClientService[0]
    HttpClientService.DeleteAsync: status from DELETE OK
removed chapter Windows Communication Foundation
```

## 向数据库写入

第 26 章“Entity Framework Core”介绍了如何使用 Entity Framework Core (EF Core) 将对象映射到关系。Web API 控制器可以轻松使用 DbContext。在示例应用中，您根本不需要更改控制器；只需为使用 EF Core 创建并注册一个不同的仓库即可。本节描述了所有所需步骤。

## 使用 EF Core

让我们从访问数据库的代码开始。若要将 EF Core 与 SQL Server 配合使用，需要将 NuGet 包 Microsoft.EntityFrameworkCore.SqlServer 添加到包含服务的库项目中。

BookChapter 类之前已定义。此类保持不变，用于从数据库填充实例。属性映射在 BookContext 类中定义。通过此类，OnModelCreating 方法被重写，以将 BookChapter 类型映射到 Chapters 表，并为 Id 列定义由数据库生成的默认唯一标识符。标题列限制为最多 120 个字符（代码文件 Async/BookServiceSample/Models/BookContext.cs）：

```csharp
public class BooksContext : DbContext
{
    public BooksContext(DbContextOptions<BooksContext> options)
        : base(options) { }

    public DbSet<BookChapter> Chapters { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<BookChapter>()
            .ToTable("Chapters")
            .HasKey(c => c.Id);
        modelBuilder.Entity<BookChapter>()
            .Property(c => c.Id)
            .HasColumnType("uniqueidentifier")
            .HasDefaultValueSql("newid()");
        modelBuilder.Entity<BookChapter>()
            .Property(c => c.Title)
            .HasMaxLength(120);
    }
}
```

使用 DI 容器时，需要添加 EF Core 和 SQL Server 以调用扩展方法 AddEntityFramework 和 AddSqlServer。刚创建的 BooksContext 也需要注册。BooksContext 类通过 AddDbContext 方法添加。使用此方法的选项，传递连接字符串（代码文件 Async/BookServiceSampleHost/Startup.cs）：

```csharp
public async void ConfigureServices(IServiceCollection services)
{
    services.AddMvc().AddXmlSerializerFormatters();
    //...
    services.AddDbContext<BooksContext>(options =>
        options.UseSqlServer(
            Configuration.GetConnectionString("BooksConnection")));
    //...
}
```

连接字符串本身在主机应用程序项目的应用程序设置中定义（配置文件 Async/BookServiceSampleHost/appsettings.json）：

```json
"ConnectionStrings": {
    "BooksConnection": "server=(localdb)\\mssqllocaldb;database=APIBooksSample;
        trusted_connection=true;MultipleActiveResultSets=true"
}
```

使用示例应用程序时，数据库将从 C# 代码自动创建。这是通过在 Startup 类的 Configure 方法中注入 BooksContext 并调用 Database 属性的 EnsureCreated 方法来完成的。如果数据库不存在，EnsureCreated 会创建数据库。如果创建了数据库，则会调用 CreateSampleChaptersAsync 方法将示例章节馈送到数据库。SampleChapters 是之前在内存章节列表中使用的同一服务（代码文件 Async/BooksServiceSampleHost/Startup.cs）：

```
public async void Configure(IApplicationBuilder app, IHostingEnvironment env,
    SampleChapters sampleChapters, BooksContext booksContext)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }

    app.UseMvc();
    // ...

    bool created = booksContext.Database.EnsureCreated();
    if (created)
    {
        await sampleChapters.CreateSampleChaptersAsync();
    }
}
```

> 注意 EF Core 还允许使用迁移创建数据库。有关如何在应用程序中实现迁移的信息，请阅读第 26 章。

## 创建数据访问服务

要使用 BooksContext，需要创建实现接口 IBookChaptersService 的服务。类 DDBookChaptersService 使用 BooksContext，而不是像 BookChaptersService 那样使用内存字典（代码文件 Async/SampleChapters/Models/DDBookChaptersService.cs）：

```csharp
public class DDBookChaptersService : IBookChaptersService
{
    private readonly BooksContext _booksContext;
    private BooksChaptersRepository _booksChapters;

    public DDBookChaptersService(BooksContext booksContext)
    {
        _booksContext = booksContext;
    }

    public async Task AddAsync(BookChapter chapter)
    {
        await _booksContext.Chapters.AddAsync(chapter);
        await _booksContext.SaveChangesAsync();
    }

    public Task<BookChapter> FindAsync(Guid id) =>
        _booksContext.Chapters.FindAsync(c => c.Id == id);

    public async Task<IEnumerable<BookChapter>> GetAllAsync() =>
        await _booksContext.Chapters.ToListAsync();
}
```
