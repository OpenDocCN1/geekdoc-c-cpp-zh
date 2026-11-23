# CREATING VIEWS

The HTML code that is returned to the client is best specified with a view. For the samples in this section, the ViewsDemoController is created. The views are all defined within the Views folder. The views for the ViewsDemo controller need a ViewsDemo subdirectory. This is a convention for the views.

Another place in which views are searched is the Shared directory. You can put views that should be used from multiple controllers (and special partial views used by all views) into the Shared directory. For example, ViewsDemoControllerApp/Controllers/ViewsDemoController.cs:

```
public ActionResult Index()
{
    return View();
}
```

Selecting the ViewsDemo directory in the Solution Explorer, you can create a view by selecting Add ➤ View from the context menu. The Add View dialog displays, as shown in Figure 41-4. To start just a simple view is created by deselecting the use of the layout or master page.

![](bbox=[0.51, 0.12, 0.88, 0.4])

# FIGURE 41-4

The action method Index uses the View method without parameters, and thus the view engine searches for a view file with the same name as the action name in the ViewsDemo directory. The View method has overloads that enable passing a different view name. In that case the view engine looks for a view with the name passed to the View method.

A view contains HTML code mixed with a little server-side code as shown. The following snippet contains the default generated HTML code (code file MVCSampleApp/Views/ViewsDemo/Index.cshtml):

```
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

# Passing Data to Views

The controller and view run in the same process. The view is directly created from within the controller. This makes it easy to pass data from the controller to the view. To pass data, a ViewDataDictionary can be used. This dictionary stores keys as string and enables object values. The ViewDataDictionary can be used