With this URL, UseService maps to the name of the controller, because the Controller suffix is automatically added; the type name is UseServiceController; and GetSampleStrings is the action, which represents a method in the UseServiceController type.

# Adding Routes

There are several reasons to add or change routes. For example, you can modify routes to use actions with the link, to define Home as the default controller, to add entries to the link, or to use multiple parameters.

You can define a route where the user can links—such as http://server/About to address the About action method in the Home controller without passing a controller name—as shown in the following snippet. Notice that the controller name is left out from the URL. The controller keyword is mandatory with the route, but you can supply it with the defaults:

```
app.UseMvc(routes => routes.MapRoute(
    name: "default",
    template: "{action=Index}/{id?}",
    defaults: new { controller = "Home", action = "Index" }
}));
```

Another scenario for changing the route is shown in the following code snippet. In this snippet, you are adding the variable language to the route. This variable is set to the section within the URL that follows the server name and is placed before the controller—for example, http://server/en/Home/About. You can use this to specify a language:

```
app.UseMvc(routes => routes.MapRoute(
    name: "default",
    template: "{controller}/{action}/{id?}",
    defaults: new { controller = "Home", action = "Index" }
)
    name: "language",
    template: "{language}/{controller}/{action}/{id?}",
    defaults: new { language = "en", controller = "Home", action = "Index" }
}));
```

If one route matches and the controller and action method are found, the route is taken; otherwise the next route is selected until one route matches.

# Using Route Constraints

When you map the route, you can specify constraints. This way, URLs other than those defined by the constraint are not possible. The following constraint defines that the language parameter can be only en or de by using the regular expression (en) | (de). URLs such as http://server/en/Home/About or http://server/de/Home/About are valid:

```
app.UseMvc(routes => routes.MapRoute(
    name: "language",
    template: "{language}/{controller}/{action}/{id?}",
    defaults: new { controller = "Home", action = "Index" },
    constraints: new { language = "^(en)|(de)*"
}));
```

Constraints can be specified within the template definition, or with the constraints definition. With the id parameter in the previous sample, the ? followed by the parameter name specifies that this parameter is optional. You can also specify a specific data type in the template, such as using int parameter type for the product ID:

```
routes.MapRoute(
    name: "products",
    template: "{controller}/{action}/{productId:int}",
    defaults: new { controller = "Home", action = "Index" });
```