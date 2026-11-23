

if (chapter == null)
{
    return NotFound();
}
else
{
    return new ObjectResult(chapter);
}

> **注意** 阅读第 31 章以了解定义路由的信息。

添加新书章节时，会添加 PostBookChapter 方法。该方法将 BookChapter 作为 HTTP 正文的一部分接收，在反序列化后分配给方法参数。如果参数 chapter 为 null，则返回 BadRequest（HTTP 错误 400）。添加 BookChapter 后，该方法返回 CreatedAtRoute。CreatedAtRoute 返回带有序列化对象的 HTTP 状态 201（Created）。返回的标头信息包含指向资源的链接—即 /API/Books/Chapters/{id}—其中 id 设置为新创建对象的标识符（代码文件 Sync/ApiBookServices/Controllers/BookChaptersController.cs）：

```csharp
// POST api/books/chapters
[HttpPost]
public IActionResult PostBookChapter([FromBody]BookChapter chapter)
{
    if (chapter == null)
    {
        return BadRequest();
    }
    _bookChaptersService.Add(chapter);
    return CreatedAtRoute(nameof(GetBookChapterById), new { id = chapter.Id },
        chapter);
}
```

更新项目基于 HTTP PUT 请求。PutBookChapter 方法从集合中更新现有项目。如果对象尚不在集合中，则返回 NotFound。如果找到对象，则对其进行更新，并返回成功结果 204—无内容且正文为空—（代码文件 Sync/ApiBookServices/Controllers/BookChaptersController.cs）：

```csharp
// PUT api/books/chapters/guid
[HttpPut("{id}")]
public IActionResult PutBookChapter(Guid id, [FromBody]BookChapter chapter)
{
    if (chapter == null || id != chapter.Id)
    {
        return BadRequest();
    }
    if (_bookChaptersService.Find(id) == null)
    {
        return NotFound();
    }
    _bookChaptersService.Update(chapter);
    return new NoContentResult();
}
```

使用 HTTP DELETE 请求，书章节将直接从字典中移除（代码文件 Sync/ApiBookServices/Controllers/BookChaptersController.cs）：

```csharp
// DELETE api/bookchapters/5
[HttpDelete("{id}")]
public void Delete(Guid id) => _bookChaptersService.Remove(id);
```

有了此控制器后，即可从浏览器进行初步测试。打开链接（您的端口号可能不同）http://localhost:10479/api/BookChapters 将返回如下所示的 JSON：

```
[{"id":"01b50bfe-1af0-44ac-baad-3d6d743b4df4","number":2,"title":"Objects and Types","pages":33},{"id":"33c122a6-2e42-4b6e-81e9-b913c1df0a77","number":1,"title":" .NET Application Architecture","pages":35},{"id":"47bf4a1e-085e-4d11-9463-2d241c9d12","number":6,"title":"Array","pages":20},{"id":"7555201c-4a2a-4a2e-a12e-42c9c8e7c0b7","number":5,"title":"Collections","pages":20},{"id":"a1a12e0b-07b6-4697-469-a7cd-c44847f7c2b1","number":3,"title":"Operators and Casts","pages":18},{"id":"1b636e90-5534-4635-b5c4-bc5a593a8d5d","number":1,"title":"Core C#","pages":42},{"id":"3871a0e-ca1a-4d63-94de-984d86b99416","number":7,"title":"Delegates, Lambdas, and Events","pages":32},{"id":"911dc72-84c4-4b0b-a674-6a7b2d47530","number":4,"title":"Generics","pages":24}]
```

## 更改响应格式

ASP.NET Web API 的 .NET Framework 版本根据客户端请求的格式返回 JSON 或 XML。使用 ASP.NET Core MVC 时，返回 ObjectResult 时默认返回 JSON。如果还需要返回 XML，可以向 Startup 类添加 AddXmlSerializerFormatters 调用。AddXmlSerializerFormatters 是 IMvcBuilder 接口的扩展方法，可以使用流式 API 将其添加到 AddMvc 方法（代码文件 Sync/BooksServicesSampleHost/Startup.cs）：

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc().AddXmlSerializerFormatters();
    services.AddSingleton<IBookChaptersService, BookChaptersService>();
    services.AddSingleton<SampleChapters>();
}
```

使用控制器时，可通过 Produces 特性指定允许的内容类型和可选择的结果（Sync/API/BookServices/Controllers/BookChaptersController.cs）：

```csharp
[Produces("application/json", "application/xml")]
[Route("api/[controller]")]
public class BookChaptersController : Controller
{
    // ...
}
```

> **注意** 本章后面在“从服务接收 XML”部分中，您将了解如何接收 XML 格式的响应。

## REST 结果和状态码

下表总结了服务基于 HTTP 方法返回的结果：

| HTTP 方法 | 描述 | 请求正文 | 响应正文 |
|---|---|---|---|
| GET | 返回资源 | 空 | 资源 |
| POST | 添加资源 | 要添加的资源 | 资源 |
| PUT | 更新资源 | 要更新的资源 | 无 |
| DELETE | 删除资源 | 空 | 空 |

下表显示了重要的 HTTP 状态码以及返回状态码的控制器方法和实例化对象。要返回任何 HTTP 状态码，可以返回可使用所需状态码初始化的 HttpStatusCodeResult 对象：

| HTTP 状态码 | 控制器方法 | 类型 |
|---|---|---|
| 200 OK | Ok | OkResult |
| 201 Created | CreatedAtRoute | CreatedAtRouteResult |
| 204 No Content | NoContent | NoContentResult |
| 400 Bad Request | BadRequest | BadRequestResult |
| 401 Unauthorized | Unauthorized | UnauthorizedResult |
| 404 Not Found | NotFound | NotFoundResult |
| 任何状态码 | | StatusCodeResult |

所有成功状态码均以 2 开头；错误状态码均以 4 开头。状态码列表可在 RFC 7231 中找到：
https://tools.ietf.org/html/rfc7231#section-6.3

## 创建异步服务

之前的示例代码使用了同步服务。将 Entity Framework Core (EF Core) 与您的仓库一起使用时，可以使用同步或异步方法。EF Core 两者均支持。但是，许多技术（例如使用 HttpClient 类调用其他服务）仅提供异步方法。这可能导致异步服务，如 Async 文件夹中的项目 BooksServiceSample 所示。

在异步项目中，IBookChaptersService 已更改为异步版本。此接口定义用于与访问异步方法的服务（例如网络或数据库客户端）一起使用。所有方法均返回 Task（代码文件 Async/BooksServiceSample/Services/IBookChaptersService.cs）：

```csharp
public interface IBookChaptersRepository
{
    Task AddAsync(BookChapter chapter);
    Task AddRangeAsync(IEnumerable<BookChapter> chapters);
    Task<BookChapter> RemoveAsync(Guid id);
    Task<IEnumerable<BookChapter>> GetAllAsync();
    Task<BookChapter> FindAsync(Guid id);
    Task UpdateAsync(BookChapter chapter);
}
```

BookChaptersService 类实现了异步方法。在从字典读取和写入时，不需要异步功能，因此要返回的 Task 是使用 FromResult 方法创建的（代码文件 Async/BooksServiceSample/Services/BookChaptersService.cs）：

```csharp
public class BookChaptersService : IBookChaptersService
{
    private readonly ConcurrentDictionary<string, BookChapter> _chapters =
        new ConcurrentDictionary<string, BookChapter>();

    public Task AddAsync(BookChapter chapter)
    {
        chapter.Id = Guid.NewGuid();
        _chapters[chapter.Id] = chapter;
        return Task.CompletedTask;
    }

    public Task AddRangeAsync(IEnumerable<BookChapter> chapters)
    {
        foreach (var chapter in chapters)
        {
            chapter.Id = Guid.NewGuid();
            _chapters[chapter.Id] = chapter;
        }
        return Task.CompletedTask;
    }

    public Task<BookChapter> RemoveAsync(Guid id)
    {
        BookChapter removed;
        _chapters.TryRemove(id, out removed);
        return Task.FromResult(removed);
    }

    public Task<IEnumerable<BookChapter>> GetAllAsync() =>
        Task.FromResult<IEnumerable<BookChapter>>(_chapters.Values);

    public Task<BookChapter> FindAsync(Guid id)
    {
        _chapters.TryGetValue(id, out BookChapter chapter);
        return Task.FromResult(chapter);
    }

    public Task UpdateAsync(BookChapter chapter)
    {
        _chapters[chapter.Id] = chapter;
        return Task.CompletedTask;
    }
}
```

API 控制器 BookChaptersController 只需进行少量更改即可实现为异步。控制器方法也返回 Task。这样可以轻松调用仓库的异步方法（代码文件 Async/BooksServiceAsyncSample/Controllers/BookChaptersController.cs）：

```csharp
[Produces("application/json", "application/xml")]
[Route("api/[controller]")]
public class BookChaptersController : Controller
{
    private readonly IBookChaptersService _bookChaptersService;

    public BookChaptersController(IBookChaptersService bookChaptersService)
    {
        _bookChaptersService = bookChaptersService;
    }

    // GET: api/bookchapters
    [HttpGet()]
    public Task<IEnumerable<BookChapter>> GetBookChaptersAsync() =>
        _bookChaptersService.GetAllAsync();

    // GET api/bookchapters/guid
    [HttpGet("{id}", Name = nameof(GetBookChapterByIdAsync))]
    public async Task<Task<ActionResult>> GetBookChapterByIdAsync(Guid id)
    {
        BookChapter chapter = await _bookChaptersService.FindAsync(id);
    }
}
```

