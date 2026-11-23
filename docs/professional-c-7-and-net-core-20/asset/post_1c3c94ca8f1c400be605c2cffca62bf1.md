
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

## Creating the OData Controller

The BooksController class needs to derive from the base class ODataController. In the following code snippet, the Get method returns a list of Book objects including the contained BookChapter objects. Instead of returning the IEnumerable interface, IQueryable is returned to enable OData queries. This interface is implemented by the DbSet class from EF Core. Returning a List<T> from in-memory data, you can convert this to IQueryable using the AsQueryable extension method. Returning a single result, for using OData functionality, you need to return a result of type SingleResult. The method SingleResult.Create creates a SingleResult class, but needs IQueryable as parameter (code file BooksODataService/Controllers/BooksController.cs):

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

The ChaptersController is implemented similarly—returning a list of BookChapter objects and a single BookChapter (code file BooksODataService/Controllers/ChaptersController.cs):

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

Other than the change with the EnableQuery attribute, no other special actions are needed for the controller.

## OData Query

Now it's an easy task to get all the books from the database using this URL. [the port number might differ on your system] with the odata route prefix as specified by the OData route in the Startup class and the name of the controller using conventions:

http://localhost:50000/odata/Books

The data returned consists of JSON data with the Book objects:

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

Similarly, the BookChapter objects are returned with this URL:

http://localhost:50000/odata/Chapters

For getting just single book, the identifier of the book can be passed with the URL. This request calls the Get action method passing the key that returns a single result:

http://localhost:50000/odata/Books(2)

You can access generated EDM information passing the $metadata string following the odata prefix:

http://localhost:50000/odata/$metadata

This returns EDM information generated from the model using the ODataConventionModelBuilder :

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

OData offers powerful query options that are supported by ASP.NET Core Web API. The OData specification allows passing parameters to the server for paging, filtering, and sorting. Let's get into these.

Each book has multiple results. With a URL query, it's also possible to just get the Title of the book:

http://localhost:5000/odata/Books(1)/Title

You can also use a relation to retrieve the book chapters:

http://localhost:5000/odata/Books(1)/Chapters

To return the number of book chapters in the database, you can use the $count function:

http://localhost:5000/odata/Chapters/$count

To return only a limited number of entities to the client, the client can limit the count using the $top parameter. This also allows paging by using $skip; for example, you can skip 3 and take 3:

http://localhost:5000/odata/Books?$top=3&$skip=3

There are many more named parameters for the Queryable attribute to restrict the query—for example, the maximum skip and top values, the maximum expansion depth, and restrictions for sorting.

To filter the requests based on properties of the Book type, the $filter option can be applied to properties of the Book. To filter only the books that are from the publisher Wrox Press, you can use the eq operator (equals) with $filter:

http://localhost:5000/odata/Books?$filter=Publisher eq 'Wrox Press'

You can use lt (less than) and gt (greater than) logical operators as well. This request returns only chapters with an id larger than 40:

http://localhost:5000/odata/Books(1)/Chapters?$filter=id gt 40

To request a sorted result, the $orderby option defines the sorting order. Adding the desc keyword makes the sorting in descending order:

http://localhost:5000/odata/Books(2)/Chapters?$orderby=Title desc

All these query functions need to be explicitly enabled. You can enable OData functions and limits by applying the EnableQuery attribute on an action method, or globally by using IRouteBuilder extension methods. With the following code snippet, the EnableQuery attribute is applied to an action method. Here, the AllowedQueryOptions property is set to the enum value AllowedQueryOptions.All. You can also define a parameter of type ODataQueryOptions that you can check for the query options sent via the URL request and validate it programmatically:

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

The EnableQuery attribute allows you to specify the maximum number of nodes returned, the maximum top and skip values, the maximum page size, whether ordering is allowed based on which properties, as well as allowed logical and arithmetic operators, allowed functions, and allowed query options.

To configure the options globally with the Startup class, you can use the SetDefaultQuerySettings method to set default values, and the GetDefaultQuerySettings method to retrieve the default values.

## USING AZURE FUNCTIONS

When you create a Web API with ASP.NET Core, you can host it either with your own Windows server running IIS, a Linux server running Apache, or even the Kestrel server without another web server front end. You can use a Platform as a Service (PaaS) offering like Azure App Services to host your Web APIs. When you use Azure App Services, you pay for a server instance based on the number of CPU cores, the size of the RAM, and the storage size. These resources are reserved for your web apps (you can run multiple Web Apps in one App Service instance).

Based on your loads, there’s another option for hosting a Web API: Consumption plan or an App Service plan. With the App Service plan, you can run the Azure Function in the same App Service you might already have. The other variant, the Consumption plan, is also known as serverless or Function as a Service (FaaS). With this option you pay for the number of requests and the memory needed for the seconds the Azure Function runs. Depending on the resources needed, this option can be a lot cheaper than using App Services, but it also can be more expensive. You also can run Azure Functions within an App Service instance, which changes this to the same payment plan as App Services.

When you use Azure Functions serverlessly, there’s still a server behind it. The technology of Azure Functions is always based on App Services. However, when you use it serverless, you don’t have control on this server, and you don’t have CPU and memory reserved. That’s why the pricing is different. For more information on the pricing model for Microsoft Azure, see https://azure.microsoft.com/pricing/.

Hosting the Azure Functions with FaaS, some limits apply. An Azure Function can run for a maximum of 10 minutes. The default timeout is 5 minutes, but this can be extended to 10 minutes. In case your Function needs to run for a longer time, you should host the Azure Function within an App Service plan.

Azure Functions are implemented with static methods. Static state is shared between multiple invocations. However, your Azure Function will be unloaded when it’s not needed, and it’s freshly loaded and instantiated when the HTTP request arrives again. A first request might need a longer time to return the result. An option like “always on” with App Services is not available with the Consumption plan. Based on the load, additional machines can automatically be started with Azure Functions, which is another feature of the Consumption plan. Just make sure to not share state between invocations in static class members. State sharing can be done using external storage features, such as Azure Storage or SQL database.

## Creating Azure Functions

If you created your Web API using services that are used via DI, and the services are defined in a .NET Standard library, you can easily use the same services from Azure Functions. When you use Visual Studio 2017, you can create an Azure Functions project by selecting the Cloud category in Add New Project and select the Azure Functions template. The Visual Studio Extension “Azure Functions and Web Jobs Tools” need to be installed for having this template option available. After selecting this option, you can see the first configuration options shown in Figure 32-6.
