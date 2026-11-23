should see that this becomes the following:

# HTML

```
<td>
    <a href="/Products/Edit/2">Edit</a> |
    <a href="/Products/Details/2">Details</a>
</td>
```

These URLs are made up of three parts:

+   Products is the name of the controller. There is a corresponding ProductsController in the project.

+   Edit and Details are the names of action methods on the controller. The ProductsController will have methods called Edit and Details.

+   The 2 is a parameter that represents the id of the product.

Each of these components is defined in a route, which is set up in the Global.asax.cs file (or the Global.asax.vb file for VB) in a method called RegisterRoutes. When the application first starts, it calls this method and passes in the System.Web.Routing.RouteTable.Routes static collection. This collection contains all the routes for the entire application.

# C#

```
public static void RegisterRoutes(RouteCollection routes)
{
    routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

    routes.MapHttpRoute(
        name: "DefaultApi",
        routeTemplate: "api/{controller}/{id}",
        defaults: new { id = RouteParameter.Optional }
    );

    routes.MapRoute(
        name: "Default",
        routeTemplate: "{controller}/{action}/{id}",
        defaults: new { controller = "Home", action =
            "Index", id = UrlParameter.Optional }
    );
}
```

# VB