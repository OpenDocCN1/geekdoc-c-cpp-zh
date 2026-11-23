

## 创建控制器

A _控制器_ reacts to requests from the user and sends a response. A view is not required as you see next.

There are some conventions with ASP.NET MVC. With the architecture of ASP.NET MVC, conventions have been preferred to configuration. The same is true with controllers. You can find controllers in the directory Controllers, and the name of the controller class must be suffixed with the name Controller.

You can easily create a controller by selecting the Controllers directory in Solution Explorer, and using the menu Add + Controller from the context menu. Figure 41-3 displays the dialog. Here the name of the controller can be set, and different scaffolding options can be configured. Currently, only the Empty controller template is used. Other templates will be shown later in this chapter in the sections Data-Driven Application and ASP.NET Web API. The first controller class created is the HomeController.

![](img/9fdff676649c44eb6299d9627f96c2c3_1348_0.png)

### 图 41-3

The generated code contains a HomeController class that derives from the base class Controller. This class also contains an Index method that corresponds to the Index action. Requesting an action as defined by the route, a method within the controller is invoked:

```csharp
public class HomeController : Controller
{
    // GET: /Home/
    public ActionResult Index()
    {
        return View();
    }
}
```

## 操作方法

A controller contains action methods. A simple action method is the Hello method from the following code snippet (code file MvcSampleApp/Controllers/HomeController.cs):

```csharp
public string Hello()
{
    return "Hello, ASP.NET MVC";
}
```

The Hello action in the Home controller can be invoked with the link http://localhost:41270/Home/Hello. Of course, the port number depends on your settings and can be configured with the web properties in the project settings. Opening this link from the browser, the controller returns just the string Hello, ASP.NET MVC — no HTML, just a string. The browser displays the string.

An action can return anything, for example, the bytes of an image, a video, XML or JSON data, or of course HTML. Views are of great help for returning HTML. Before getting into views, look at more controller features.

## 参数

Action methods can be declared with parameters like in the following code snippet:

```csharp
public string Greeting(string name)
{
    return HttpUtility.HtmlEncode("Hello, " + name);
}
```

With this declaration, the Greeting action method can be invoked requesting this URL passing a value with the name parameter in the URL: http://localhost:41270/Home/Greeting?name=Stephanie

To use links that can be better remembered, route information can be used to specify the parameters. With the default route configuration, the Greeting2 action method is specified with the id parameter because the route specifies this parameter value:

```csharp
public string Greeting2(string id)
{
    return HttpUtility.HtmlEncode("Hello, " + id);
}
```

Now this link can be used, and the id parameter contains the string Matthias: http://localhost:41270/Home/Greeting2/Matthias

Action methods can also be declared with any number of parameters. You can add the Add action method to the Home controller with two parameters:

```csharp
public int Add(int x, int y)
{
    return x + y;
}
```

You can invoke this action with the URL http://localhost:41270/Home/Add?x=4&y=5 to fill the x and y parameters.

With multiple parameters, you can also define a route to pass the values with a different link. The following code snippet shows an additional route defined in the route table to specify multiple parameters that fill the variables x and y (code file MVCSampleApp/Global.asax.cs):

```csharp
routes.MapRoute(
    "MultiParameters",
    "Home/Add/{x}/{y}",
    url: "MultiParameters/{controller}/{action}/{x}/{y}",
    defaults: new { controller = "Home", action = "Index" }
);
```

Now the same action as before can be invoked using this URL: http://localhost:41270/Home/Add/7/2.

## 返回数据

So far you returned only string values from the controller. Usually, an ActionResult or a class that derives from ActionResult is returned.

Following are several examples with the ResultController class (code file MVCSampleApp/Controllers/ResultController.cs). The first code snippet uses of the ContentResult class to return simple text content. Instead of creating an instance of the ContentResult class and returning the instance, methods from the base class Controller can be used to return ActionResults. Here, the method Content is used to return text content. The Content method enables specifying the content, the MIME type, and encoding:

```csharp
public ActionResult ContentDemo()
{
    return Content("Hello World", "text/plain");
}
```

With the JavaScript method, JavaScript code can be returned. The method automatically sets the MIME type to application/x-javascript with the sample code:

```csharp
public ActionResult JavaScriptDemo()
{
    return JavaScript("<script>function foo { alert('foo'); }</script>");
}
```

To return JSON (which is the preferred from JavaScript), the Json method can be used. With the sample code, a menu object is created. To allow a HTTP GET request from the client, JsonRequestBehavior.AllowGet must be specified with the Json method. A different way to use JSON would be to use it from within server-side code in a view where a GET request wouldn't be necessary:

```csharp
public ActionResult JsonDemo()
{
    var m = new Menu
    {
        Id = 3,
        Text = "Grilled sausage with sauerkraut und potatoes",
        Price = 12.90,
        Category = "Main"
    };
    return Json(m, JsonRequestBehavior.AllowGet);
}
```

The menu class is defined within the Models directory and defines a simple POCO class to contain some properties (class file MVCSampleApp/Models/Menu.cs):

```csharp
public class Menu
{
    public int Id { get; set; }
    public string Text { get; set; }
    public double Price { get; set; }
    public string Category { get; set; }
}
```

The client sees this JSON data in the response body that can now easily be used as a JavaScript object:

```json
{"Id":3,"Text":"Grilled sausage with sauerkraut und potatoes","Price":12.9,"Category":"Main"}
```

Using the Redirect method of the Controller class, the client receives a HTTP redirect request. After receiving the redirect request, the browser requests the link it received. The Redirect method returns a RedirectResult (code file MVCSampleApp/Controllers/ResultController.cs):

```csharp
public ActionResult RedirectDemo()
{
    return Redirect("http://www.cninnovation.com");
}
```

You can also build a redirect request to the client by specifying a redirect to another controller and action. RedirectToRoute returns a RedirectToRouteResult that enables specifying route names, controllers, actions, and parameters. This builds a link that is returned to the client with an HTTP redirect request:

```csharp
public ActionResult RedirectToRouteDemo()
{
    return RedirectToRoute(new { controller = "Home", action="Hello" });
}
```

With the File method depending on different overloads of the method, FilePathResult, FileContentResult, and FileStreamResult can be returned. The different return types depend on the parameters used, for example, a string for a file path, a Stream for a stream result, and a byte array for a content result. The sample code returns a FilePathResult specifying a JPEG filename that is also defined with the contentType parameter:

```csharp
public ActionResult FileDemo()
{
    return File("~/Content/Images/Stephanie.jpg", "image/jpg");
}
```

The next section shows how to return different ViewResult variants.

## 创建视图

The HTML code that is returned to the client is best specified with a view. For the samples in this section, the ViewsDemoController is created. The views are all defined within the Views folder. The views for the ViewsDemo controller need a ViewsDemo subdirectory. This is a convention for the views.

Another place in which views are searched is the Shared directory. You can put views that should be used from multiple controllers (and special partial views used by all views) into the Shared directory. For example, MVCSampleApp/Controllers/ViewsDemoController.cs:

```csharp
public ActionResult Index()
{
    return View();
}
```

Selecting the ViewsDemo directory in the Solution Explorer, you can create a view by selecting Add ➤ View from the context menu. The Add View dialog displays, as shown in Figure 41-4. To start just a simple view is created by deselecting the use of the layout or master page.

![](img/9fdff676649c44eb6299d9627f96c2c3_1351_0.png)

### 图 41-4

The action method Index uses the View method without parameters, and thus the view engine searches for a view file with the same name as the action name in the ViewsDemo directory. The View method has overloads that enable passing a different view name. In that case the view engine looks for a view with the name passed to the View method.

A view contains HTML code mixed with a little server-side code as shown. The following snippet contains the default generated HTML code (code file MVCSampleApp/Views/ViewsDemo/Index.cshtml):

```razor
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Index</title>
</head>
<body>
    <div>
    </div>
</body>
</html>
```

Server-side code is written using the @ sign: the Razor syntax. This syntax is discussed in the section Razor Syntax. Before getting into the details of the Razor syntax, the next section shows how to pass data from a controller to a view.

## 将数据传递到视图

The controller and view run in the same process. The view is directly created from within the controller. This makes it easy to pass data from the controller to the view. To pass data, a ViewDataDictionary can be used. This dictionary stores keys as string and enables object values. The ViewDataDictionary can be used

