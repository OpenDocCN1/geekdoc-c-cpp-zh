

![](img/f39ef1cbdb002552be11a83e02969baf_1111_0.png)

图 32-1

现在，让我们从模型开始。在项目 BookService 中，Models 目录用于数据模型。你可以将实体类型添加到此目录，以及返回模型类型的仓库。创建的服务返回书籍章节列表，并允许动态添加和删除章节。

## 定义模型

首先，你需要一个表示要返回和更改的数据的类型。在 Models 目录中定义的类名为 BookChapter，包含用于表示章节的简单属性（代码文件 Sync/BookServices/Models/BookChapter.cs）：

```
public class BookChapter
{
    public Guid Id { get; set; }
    public int Number { get; set; }
    public string Title { get; set; }
    public int Pages { get; set; }
}
```

## 创建服务

接下来，你创建一个服务。服务提供的方法由接口 IBookChaptersService 定义——用于检索、添加和更新书籍章节的方法（代码文件 Sync/BookServices/BookServices/BookServicesService.cs）：

```
public interface IBookChaptersService
{
    void Add(BookChapter bookChapter);
    void AddRange(IEnumerable<BookChapter> chapters);
    IEnumerable<BookChapter> GetAll();
    BookChapter Find(Guid id);
    BookChapter Remove(Guid id);
    void Update(BookChapter bookChapter);
}
```

服务的实现由类 BookChaptersService 定义。书籍章节存储在一个集合类中。因为来自不同客户端请求的多个任务可以并发访问集合，所以书籍章节使用 ConcurrentDictionary 类型。该类是线程安全的。Add、Remove 和 Update 方法使用集合来添加、删除和更新书籍章节（代码文件 BookChaptersService/Services/BookChaptersService.cs）：

```
public class BookChaptersService : IBookChaptersService
{
    private readonly ConcurrentDictionary<Guid, BookChapter> _chapters =
        new ConcurrentDictionary<Guid, BookChapter>();

    public void Add(BookChapter chapter)
    {
        chapter.Id = Guid.NewGuid();
        _chapters[chapter.Id] = chapter;
    }

    public void AddRange(IEnumerable<BookChapter> chapters)
    {
        foreach (var chapter in chapters)
        {
            chapter.Id = Guid.NewGuid();
            _chapters[chapter.Id] = chapter;
        }
    }

    public BookChapter Find(Guid id)
    {
        _chapters.TryGetValue(id, out BookChapter chapter);
        return chapter;
    }

    public IEnumerable<BookChapter> GetAll() => _chapters.Values;

    public BookChapter Remove(Guid id)
    {
        BookChapter removed;
        _chapters.TryRemove(id, out removed);
        return removed;
    }

    public void Update(BookChapter chapter) =>
        _chapters[chapter.Id] = chapter;
}
```

> **注意** 使用示例代码时，Remove 方法确保传递的带有 id 参数的 BookChapter 不在字典中。如果字典中已经不包含该书籍章节，那也没问题。
> 
> Remove 方法的另一种实现可以在找不到传递的书籍章节时抛出异常。控制器可以将此错误更改为返回 HTTP 未找到状态码（404）。
> 
> Microsoft REST API 指南（https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md）规定 DELETE 请求应是幂等的，因此多次请求应返回相同的结果。

> **注意** 并发集合在第 11 章“特殊集合”中讨论。

为了在首次访问服务时提供一些示例章节，类 SampleChapters 使用章节信息填充书籍章节服务（代码文件 Sync/BookServices/Services/SampleChapters.cs）：

```
public class SampleChapters
{
    private readonly IBookChaptersService _bookChaptersService;
    public SampleChapters(IBookChaptersService bookChapterService)
    {
        _bookChaptersService = bookChapterService;
    }

    private string[] sampleTitles = new[]
    {
        ".NET Application Architectures",
        "Core C#",
        "Objects and Types",
        "Object-Oriented Programming with C#",
        "Generics",
        "Operators and Casts",
        "Arrays",
        "Delegates, Lambdas, and Events",
        "Windows Communication Foundation"
    };
    private int[] chapterNumbers = { 1, 2, 3, 4, 5, 6, 7, 8, 44 };
    private int[] numberPages = { 35, 42, 33, 20, 24, 38, 20, 32, 44 };

    public void CreateSampleChapters()
    {
        var chapters = new List<BookChapter>();
        for (int i = 0; i < 8; i++)
        {
            chapters.Add(new BookChapter
            {
                Number = chapterNumbers[i],
                Title = sampleTitles[i],
                Pages = numberPages[i]
            });
        }
        _bookChaptersService.AddRange(chapters);
    }
}
```

在托管应用程序中，引用了库。为了使服务可用，需要将它们注册到依赖注入（DI）容器中。这是在 Startup 类中完成的。

在启动时，BookChaptersService 服务和 SampleChapters 服务通过 DI 容器的 AddSingleton 方法请求，为所有请求该服务的客户端创建一个实例。因为 BookChaptersService 注册为单例，它可以从多个线程并发访问；这就是为什么其实现中需要 ConcurrentDictionary（代码文件 Sync/BookServiceSampleHost/Startup.cs）：

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();
    // ...
    services.AddSingleton<IBookChaptersService, BookChaptersService>();
    services.AddSingleton<SampleChapters>();
}
```

创建示例章节的调用在 Configure 方法中完成。在这里，SampleChapters 对象被注入，并在方法的实现中通过调用 CreateSampleChapters 创建示例章节（代码文件 Sync/BookServicesSampleHost/Startup.cs）：

```
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
    SampleChapters sampleChapters)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }

    app.UseMvc();
    sampleChapters.CreateSampleChapters();
}
```

## 创建控制器

Web API 控制器使用书籍章节服务。可以从解决方案资源管理器的上下文菜单“添加新项目”➤“Web API 控制器类”中创建控制器。用于管理书籍章节的控制器类名为 BookChaptersController。该类派生自基类 Controller。控制器的路由由 Route 特性定义。路由以 api 开头，后跟控制器的名称——即控制器类名称（不带 Controller 后缀）。BookChaptersController 的构造函数需要一个实现 IBookChaptersService 接口的对象。该对象通过 DI 注入（代码文件 Sync/ApiBookServices/Controllers/BookChaptersController.cs）：

```
[Produces("application/json", "application/xml")]
[Route("api/[controller]")]
public class BookChaptersController : Controller
{
    private readonly IBookChaptersService _bookChaptersService;

    public BookChaptersController(IBookChaptersService bookChaptersService)
    {
        _bookChaptersService = bookChaptersService;
    }

    ...
```

从模板创建的 Get 方法被重命名并修改，以返回类型为 IEnumerable<BookChapter> 的完整集合（代码文件 Sync/ApiBookServices/Controllers/BookChaptersController.cs）：

```
// GET api/bookchapters
[HttpGet]
public IEnumerable<BookChapter> GetBookChapters() =>
    _bookChaptersService.GetAll();
```

带参数的 Get 方法被重命名为 GetBookChaptersById，并使用 Find 方法过滤存储库的字典。过滤器的参数 id 从 URL 中获取。如果未找到章节，存储库的 Find 方法返回 null。在这种情况下，返回 NotFound。NotFound 返回 404（未找到）响应。找到对象时，通过创建一个新的 ObjectResult 来返回它。ObjectResult 在正文中返回带有书籍章节的状态码 200（代码文件 Sync/ApiBookServices/Controllers/BookChaptersController.cs）：

```
// GET api/bookchapters/{guid}
[HttpGet("{id}", Name = nameof(GetBookChaptersById))]
public IActionResult GetBookChaptersById(Guid id)
{
    BookChapter chapter = _bookChaptersService.Find(id);
```

