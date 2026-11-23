
![](img/f39ef1cbdb002552be11a83e02969baf_1145_0.png)

## FIGURE 32-6

With these options, you can select the type of the trigger when the Function should be invoked. Many different triggers are available. Examples for these triggers are when some data is written to Azure Cosmos DB, a WebHook is activated, events happen on Microsoft Graph, an SMS arrives, events arrive at Event Hubs, events occur in Blob Storage, and many more. The most commonly used triggers show up in this dialog; these are HTTP requests, items in the Azure Storage Queue, and timing events. With Storage queues, a Function can start when a message arrives in a queue. With the Timer trigger, you can specify a time interval, or start the Function at specific times, such as every Saturday or on every 1st Monday of a month. Azure Functions are a good practice to run background functionality needed on a time interval—for example, a stored procedure to clean up or analyze data. As this chapter is about Web APIs, here the HTTP trigger will be used—a trigger that fires on receiving HTTP requests.

Other options to select are the version of Azure Functions. With Azure Functions 1.0, a .NET Framework library is created. Azure Functions 2.0 makes use of .NET Standard 2.0, which is typically the best option. You just need to pay attention to what triggers are available with which version you select. At the time of this writing, Webhooks are not available for Azure Functions 2.0, but they are available with Azure Functions 1.0.

You also need a Storage Account with Azure Functions. To create and test Azure Functions on your local system, a Storage Emulator is available. The Storage Account is needed to write log information from Azure Functions.

With Access rights you specify for whom the functions should be available. You can choose to invoke the Function to be accessible only from other Functions but not from the public. Here we select Anonymous for the access rights to access the Azure Function from the outside.

When you create the project, a .NET Standard 2.0 library that references the NuGet package Microsoft.NET.Sdk.Functions is created. The library contains the source file Function1.cs with a simple Hello, name implementation for a GET request. This will be changed in the next section to invoke the BookChaptersService on GET, POST, and PUT requests.

## Using a Dependency Injection Container

Although the BookChaptersService can be easily instantiated via a default constructor, this is not possible with many other services, such as with the DBBookChaptersService that requires a BookContext in the constructor. That’s why it’s useful to add the DI container Microsoft.Extensions.DependencyInjection NuGet package.

The static constructor of the BookFunction class—the class that hosts the Azure Function—invokes the ConfigureServices method where the services are registered in the DI container, the FeedSampleChapters method where sample chapters are added using the SampleChapters class, and the GetRequiredServices method where services are retrieved that are used later by all the features from the Azure Function (code file Sync/BookFunctionApp/BookFunction.cs):

```
public static class BookFunction
{
    static BookFunction()
    {
        ConfigureServices();
        FeedSampleChapters();
        GetRequiredServices();
    }
    // ...
```

The ConfigureServices method configures services into the DI container, which is functionality you’ve already seen several times as you’ve used ASP.NET Core:

```
private static void configureServices()
{
    var services = new ServiceCollection();
    services.AddSingleton<IBookChaptersService, BookChaptersService>();
    services.AddSingleton<SampleChapters>();
    ApplicationServices = services.BuildServiceProvider();
}
```

```
public static IServiceProvider ApplicationServices { get; private set; }
```

To have some sample chapters available without needing to create a database, the CreateSampleChapters method creates some in-memory chapters using the BookChaptersService. Remember to not share state in memory when using Azure Functions in production. I’m using it here, though, because it’s easier to demonstrate for the example. For a short time, this data survives, but when the function is idle for a long enough time, or because of a higher load multiple instances are created simultaneously, you might get unexpected results. To use the database for a stable outcome, you just need to change the service registration from the BookChaptersService to the DBBookChaptersService and add the EF Core context as well:

```
private static void FeedSampleChapters()
{
    var sampleChapters =
    ApplicationServices.GetRequiredService<SampleChapters>();
    sampleChapters.CreateSampleChapters();
}
```

The IBookChaptersService is needed from GET, POST, and PUT requests to the Azure Function; that’s why this service is retrieved and stored within a static variable. When you use the static constructor to invoke GetRequiredServices, this method is invoked every time the host is started again:

```
private static void GetRequiredServices()
{
    s_bookChaptersService =
    ApplicationServices.GetRequiredService<IBookChaptersService>();
}
```

```
private static IBookChaptersService s_bookChaptersService;
```

After the setup of the Azure Function is complete, you can step into implementing the main functionality in the next section.

## Implementing GET, POST, and PUT Requests

The heart of an Azure Function is defined with the static Run method. The name of the function is defined by the FunctionName attribute. The parameters differ on the trigger type. The sample code specifies a trigger on an HTTP request using the HttpTrigger attribute. Because of this attribute, the first parameter of the Run method is of type HttpRequest. This type contains information on the HTTP request and allows sending an HTTP response. The HttpTrigger attribute specifies the AuthorizationLevel that you specified when creating the application and follows it with a variable parameter list of the HTTP verbs when the Azure Function should be activated. You also can specify route information to this Azure Function with parameters. Parameters you define with the route can also be added as parameters to the Run method. The last parameter of the Run method is the TraceWriter. This writer is used to log information into the Azure Storage account that was specified when you created the application. With the implementation of the Run method, a switch is done to invoke DoGet, DoPost, and DoPut methods based on the HTTP method received (code file Sync/BookFunctionApp/BookFunction.cs):

```
[FunctionName("BookFunction")]
public static IActionResult Run([HttpTrigger(AuthorizationLevel.Anonymous,
"get", "post", "put", Route = "null")]HttpRequest req, TraceWriter log)
{
    log.Info("C# HTTP trigger function processed a request.");

    IActionResult result = null;
    switch (req.Method)
    {
        case "GET":
            result = DoGet(req);
            break;
        case "POST":
            result = DoPost(req);
            break;
        case "PUT":
            result = DoPut(req);
            break;
        default:
            result = new BadRequestResult();
            break;
    }
    return result;
}
```

With a GET request, the client can retrieve all book chapters or just a single one. If the HTTP URL contains a query id (/api?id=Guid), the identifier is parsed, and the Find method of the IBookChaptersService is invoked. Based on the result of the Find method, either a NotFoundResult is returned or an OkObjectResult that includes the book chapter in the HTTP body is returned. If id is not part of the query, all book chapters are retrieved using the GetAll method, and the result list is put into the constructor of the OkObjectResult (code file Sync/BookFunctionApp/BookFunction.cs):

```
private static IActionResult DoGet(HttpRequest req)
{
    string id = req.Query["id"];
    if (id != null)
    {
        Guid guid = Guid.Parse(id);
        var chapter = s_bookChaptersService.Find(guid);
        if (chapter == null)
        {

```
