

```
{
    app.UseDeveloperExceptionPage();
})

var builder = new ODataConventionModelBuilder(app.ApplicationServices);
builder.EntitySet<Book>("Books");
builder.EntitySet<BookChapter>("BookChapters");

app.UseMvc(routeBuilder =>
    routeBuilder.MapODataServiceRoute("ODataRoute", "odata",
    builder.GetEdmModel()));
}
```

## 创建 OData 控制器

BooksController 类需要继承自基类 ODataController。在以下代码片段中，Get 方法返回包含所含 BookChapter 对象的 Book 对象列表。与返回 IEnumerable 接口不同，返回 IQueryable 以启用 OData 查询。此接口由 EF Core 的 DbSet 类实现。从内存数据返回 List<T> 时，可以使用 AsQueryable 扩展方法将其转换为 IQueryable。返回单个结果时，为使用 OData 功能，需要返回 SingleResult 类型的结果。方法 SingleResult.Create 创建一个 SingleResult 类，但需要 IQueryable 作为参数（代码文件 BooksODataService/Controllers/BooksController.cs）：

```csharp
public class BooksController : ODataController
{
    private readonly BooksContext _booksContext;
    public BooksController(BooksContext booksContext)
    {
        _booksContext = booksContext;
    }

    public IQueryable<Book> Get() =>
        _booksContext.Books.Include(b => b.Chapters);

    [EnableQuery()]
    public SingleResult<Book> Get([FromODataUri] int id) =>
        SingleResult.Create(_booksContext.Books.Where(b => b.Id == id));
}
```

ChaptersController 的实现方式类似——返回 BookChapter 对象列表和单个 BookChapter（代码文件 BooksODataService/Controllers/ChaptersController.cs）：

```csharp
public class ChaptersController : ODataController
{
    private readonly BooksContext _booksContext;
    public ChaptersController(BooksContext booksContext)
    {
        _booksContext = booksContext;
    }

    public IQueryable<BookChapter> Get() =>
        _booksContext.Chapters.Include(c => c.Book);

    [EnableQuery()]
    public SingleResult<BookChapter> Get([FromODataUri] int key) =>
        SingleResult.Create(_booksContext.Chapters.Where(c => c.Id == key));
}
```

除了 EnableQuery 特性的更改外，控制器不需要其他特殊操作。

## OData 查询

现在，使用以下 URL 从数据库获取所有图书是一项简单的任务。[端口号在您的系统上可能不同] 使用 Startup 类中 OData 路由指定的 odata 路由前缀和按约定命名的控制器名称：

http://localhost:50000/odata/Books

返回的数据由包含 Book 对象的 JSON 数据组成：

```json
{"odata.context":"http://localhost:50000/odata/$metadata#Books",
"value":[
{"id":1,"isbn":"978-1-119-44927-0",
"title":"Professional C# 7 and .NET Core 2",
"publisher":"Wrox Press"},
{"id":2,"isbn":"978-1-119-69660-3",
"title":"Professional C# 6 and .NET Core 1.0",
"publisher":"Wrox Press"},
{"id":3,"isbn":"978-1-118-83303-2",
"title":"Professional C# 5 and .NET 4.5.1",
"publisher":"Wrox Press"}]}
```

同样，BookChapter 对象通过以下 URL 返回：

http://localhost:50000/odata/Chapters

要获取单本书，可以通过 URL 传递图书标识符。此请求调用传递键的 Get 操作方法，该方法返回单个结果：

http://localhost:50000/odata/Books(2)

可以通过在 odata 前缀后传递 $metadata 字符串来访问生成的 EDM 信息：

http://localhost:50000/odata/$metadata

这将返回使用 ODataConventionModelBuilder 从模型生成的 EDM 信息：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<edmx:Edmx xmlns:edmx="http://docs.oasis-open.org/odata/ns/edmx" Version="4.0">
<edmx:DataServices>
<Schema xmlns="http://docs.oasis-open.org/odata/ns/edm"
Namespace="BookDataService.Models">
<EntityType Name="Book">
<Key>
<PropertyRef Name="Id"/>
</Key>
<Property Name="Id" Nullable="false" Type="Edm.Int32"/>
<Property Name="Isbn" Type="Edm.String"/>
<Property Name="Title" Type="Edm.String"/>
<NavigationProperty Name="Chapters"
Type="Collection(BookDataService.Models.BookChapter)"/>
</EntityType>
<EntityType Name="BookChapter">
<Key>
<PropertyRef Name="Id"/>
</Key>
<Property Name="Id" Nullable="false" Type="Edm.Int32"/>
<Property Name="BookId" Type="Edm.Int32"/>
<Property Name="Title" Type="Edm.String"/>
<Property Name="Number" Nullable="false" Type="Edm.Int32"/>
<NavigationProperty Name="Book"
Type="BookDataService.Models.Book"
ReferentialConstraint Property="BookId"
ReferencedProperty="Id"/>
</NavigationProperty>
</EntityType>
</Schema>
</edmx:DataServices>
</edmx:Edmx>
```

```xml
<Schema xmlns="http://docs.oasis-open.org/odata/ns/edm"
	Namespace="DoFactory">
	<EntityContainer Name="Container">
		<EntitySet Name="Books" EntityType="BooksDataService.Models.Book">
			<NavigationPropertyBinding Target="Chapters" Path="Chapters"/>
		</EntitySet>
		<EntitySet Name="Chapters">
			<NavigationPropertyBinding Target="BooksDataService.Models.BookChapter"/>
			<NavigationPropertyBinding Target="Books" Path="Book"/>
		</EntitySet>
	</EntityContainer>
</Schema>
</edmx:DataServices>
</edmx:Edmx>
```

OData 提供了 ASP.NET Core Web API 支持的强大查询选项。OData 规范允许向服务器传递用于分页、筛选和排序的参数。让我们深入了解这些。

每本书都有多个结果。通过 URL 查询，也可以仅获取图书的标题：

http://localhost:5000/odata/Books(1)/Title

也可以使用关系来检索图书章节：

http://localhost:5000/odata/Books(1)/Chapters

要返回数据库中图书章节的数量，可以使用 $count 函数：

http://localhost:5000/odata/Chapters/$count

要向客户端返回有限数量的实体，客户端可以使用 $top 参数限制数量。这也允许使用 $skip 进行分页；例如，可以跳过 3 个并获取 3 个：

http://localhost:5000/odata/Books?$top=3&$skip=3

Queryable 特性有更多命名参数可用于限制查询——例如，最大跳过和获取值、最大展开深度以及排序限制。

要根据 Book 类型的属性筛选请求，可以将 $filter 选项应用于 Book 的属性。要仅筛选来自 Wrox Press 出版社的图书，可以将 eq 运算符（等于）与 $filter 一起使用：

http://localhost:5000/odata/Books?$filter=Publisher eq 'Wrox Press'

也可以使用 lt（小于）和 gt（大于）逻辑运算符。此请求仅返回 id 大于 40 的章节：

http://localhost:5000/odata/Books(1)/Chapters?$filter=id gt 40

要请求排序后的结果，$orderby 选项定义排序顺序。添加 desc 关键字可使排序为降序：

http://localhost:5000/odata/Books(2)/Chapters?$orderby=Title desc

所有这些查询函数都需要显式启用。可以通过在操作方法上应用 EnableQuery 特性，或使用 IRouteBuilder 扩展方法全局启用 OData 函数和限制。使用以下代码片段，EnableQuery 特性应用于操作方法。在此，AllowedQueryOptions 属性设置为枚举值 AllowedQueryOptions.All。还可以定义 ODataQueryOptions 类型的参数，以检查通过 URL 请求发送的查询选项并以编程方式验证它：

```csharp
[EnableQuery(AllowedQueryOptions = AllowedQueryOptions.All)]
public IQueryable<Book> Get(ODataQueryOptions options)
{
    ODataValidationSettings settings = new ODataValidationSettings()
    {
        MaxExpansionDepth = 4
    };
    options.Validate(settings);
    var books = _booksContext.Books.Include(b => b.Chapters);
    return books;
}
```

EnableQuery 特性允许您指定返回的节点最大数量、最大 top 和 skip 值、最大页面大小、基于哪些属性是否允许排序，以及允许的逻辑和算术运算符、允许的函数和允许的查询选项。

要使用 Startup 类全局配置选项，可以使用 SetDefaultQuerySettings 方法设置默认值，并使用 GetDefaultQuerySettings 方法检索默认值。

## 使用 Azure Functions

使用 ASP.NET Core 创建 Web API 时，可以在自己的运行 IIS 的 Windows 服务器、运行 Apache 的 Linux 服务器上托管，甚至可以在没有其他 Web 服务器前端的情况下使用 Kestrel 服务器。可以使用 Azure App Services 等平台即服务 (PaaS) 产品来托管 Web API。使用 Azure App Services 时，需根据 CPU 核心数、RAM 大小和存储大小为服务器实例付费。这些资源专为您的 Web 应用保留（您可以在一个 App Service 实例中运行多个 Web 应用）。

根据负载，托管 Web API 还有另一种选择：消耗计划或应用服务计划。使用应用服务计划，可以在可能已有的同一应用服务中运行 Azure Function。另一种变体，消耗计划，也称为无服务器或函数即服务 (FaaS)。使用此选项，需根据请求数量和 Azure Function 运行所需秒数的内存付费。根据所需资源，此选项可能比使用应用服务便宜得多，但也可能更昂贵。还可以在应用服务实例中运行 Azure Functions，这会将其更改为与应用服务相同的付费计划。

以无服务器方式使用 Azure Functions 时，其背后仍有服务器。Azure Functions 的技术始终基于应用服务。但是，以无服务器方式使用时，您无法控制此服务器，也没有保留 CPU 和内存。这就是定价不同的原因。有关 Microsoft Azure 定价模型的更多信息，请参阅 https://azure.microsoft.com/pricing/。

使用 FaaS 托管 Azure Functions 时，存在一些限制。Azure Function 最多可运行 10 分钟。默认超时为 5 分钟，但可以延长至 10 分钟。如果 Function 需要运行更长时间，应在应用服务计划内托管 Azure Function。

Azure Functions 使用静态方法实现。静态状态在多个调用之间共享。但是，当不需要 Azure Function 时，它会被卸载，并在 HTTP 再次到达时重新加载和实例化。首次请求可能需要更长时间才能返回结果。应用服务中的“始终启用”等选项在消耗计划中不可用。根据负载，Azure Functions 可以自动启动更多计算机，这是消耗计划的另一项功能。只需确保不要在静态类成员之间共享调用状态。状态共享可以使用外部存储功能（例如 Azure 存储或 SQL 数据库）来完成。

## 创建 Azure Functions

如果使用通过 DI 使用的服务创建了 Web API，并且服务在 .NET Standard 库中定义，则可以轻松从 Azure Functions 使用相同的服务。使用 Visual Studio 2017 时，可以通过在“添加新项目”中选择“云”类别并选择 Azure Functions 模板来创建 Azure Functions 项目。需要安装 Visual Studio 扩展“Azure Functions 和 Web 作业工具”才能提供此模板选项。选择此选项后，可以看到图 32-6 中显示的首个配置选项。

