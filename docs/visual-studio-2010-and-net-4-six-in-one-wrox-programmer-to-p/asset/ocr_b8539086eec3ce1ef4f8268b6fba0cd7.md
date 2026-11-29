# LISTING 17-1: Code for the Combined-Page Mode in the Global.asax File

```
public static void RegisterRoutes(RouteCollection routes)
{
    DefaultModel.RegisterContext(typeof(RetroGamesDataContext),
        new ContextConfiguration() { ScaffoldAllTables =
            true });
    // Original URL routing
    //routes.Add(new DynamicDataRoute("*{table}/{action}.aspx") {
    // Constraints = new RouteValueDictionary(new { action =
    // "List|Details|Edit|Insert" }),
    // Model = DefaultModel
    //});

    // Customized URL routing
    routes.Add(new DynamicDataRoute("*{action}/{table}.aspx")
    //({
    // Constraints = new RouteValueDictionary(new { action =
    // "List|Details|Edit|Insert" }),
    // Model = DefaultModel
    //});

    // Combined-page mode
    routes.Add(new DynamicDataRoute("{table}/ListDetails.aspx")
    {
    Action = PageAction.List,
    ViewName = "ListDetails",
    Model = DefaultModel
    });

    routes.Add(new DynamicDataRoute("{table}/ListDetails.aspx")
    {
    Action = PageAction.Details,
    ViewName = "ListDetails",
    Model = DefaultModel
    });
)
```

Code file [RetroGamesWeb/Global.asax] available for download at Wrox.com

After making the aforementioned changes, all the operations work on the same URL,
http://localhost:2952/RetroGamesWeb/Games/ListDetails.aspx.

Notice that ListDetails is the combination of List and Details. The template page is different than
the List template used in the previous cases.

# Performing CRUD Operations on the Same Page

The behavior of the Dynamic Data website will be slightly different because all the CRUD
operations are going to run on the same page. Thus, a new selection mechanism is available to
choose the active record, and different buttons provide access to the different operations.