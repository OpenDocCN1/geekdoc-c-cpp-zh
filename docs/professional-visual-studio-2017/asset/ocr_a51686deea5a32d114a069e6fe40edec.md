```
Shared Sub RegisterRoutes(ByVal routes As RouteCollection)
    routes.IgnoreRoute("{resource}.axd/{*pathInfo}")
    routes.MapHttpRoute( _
        "DefaultApi", _
        "api/{controller}/{id}", _
        New { .id = RouteParameter.Optional } _
    )

    routes.MapRoute( _
        "Default", _
        "{controller}/{action}/{id}", _
        New With {.controller = "Home", .action = "Index", _
            .id = UrlParameter.Optional } _
    )
End Sub
```

The first method call tells the routing engine that it should ignore all requests for .axd files. When an incoming URL matches this route, the engine will completely ignore it and allow other parts of the application to handle it. This method can be handy if you want to integrate Web Forms and MVC into a single application. All you need to do is ask the routing engine to ignore .aspx and .asmx files.

The second method call defines a new Route and adds it to the collection. This overload of MapRoute method takes three parameters. The first parameter is a name, which can be used as a handle to this route later on. The second parameter is a URL template. This parameter can have normal text along with special tokens inside of braces. These tokens will be used as placeholders that are filled in when the route matches a URL. Some tokens are reserved and will be used by the MVC routing engine to select a controller and execute the correct action. The final parameter is a dictionary of default values. You can see that this "Default" route matches any URL in the form /controller/action/id where the default controller is Home, the default action is Index, and the id parameter defaults to an empty string.

When a new HTTP request comes in, each route in the RouteCollection tries to match the URL against its URL template in the order that they are added. The first route that can do so fills in any default values that haven't been supplied. When these values have all been collected, a Controller is created and an action method is called.