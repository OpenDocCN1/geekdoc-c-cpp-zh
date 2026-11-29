# TABLE 17-1: Default Relative URLs for the Different Operations on the Game Table

| OPERATION | RELATIVE URL |
| :--- | :--- |
| Create (insert a new record) | Games/Insert.aspx |
| Update (edit an existing record) | Games/Edit.aspx?GameId=GameIdToEdit |
| View details | Games/Details.aspx?GameId=GameIdToView |
| List (show all the record from the table) | Games/List.aspx |

As you can see in Table 17-1, the URLs are composed of the entity name (Games for the Game table), followed by the operation's name. If the operation requires a record, it adds the primary key to identify the record as a parameter, and it names the parameter with the primary key field's name (for example, GameId).

Therefore, if you add a Manufacturer table, using the same templates, you will be able to edit the data for the manufacturer with the ManufacturerId = 50 entering the following URL in your web browser:

```
http://localhost:2952/RetroGamesWeb1/Manufacturers/Edit.aspx?ManufacturerId=50
```

You will also be able to list all the records for this new table by entering the following URL in your web browser:

```
http://localhost:2952/RetroGamesWeb1/Manufacturers/List.aspx
```

> As you can see, the Dynamic Data website exposes a lot of information about the underlying database model in the URLs. Therefore, as previously explained, it is very important to consider security issues before publishing an ASP.NET website using the Dynamic Data framework.

The Global.asax file contains the route definition that enables the previously explained separate-page mode, where different pages perform the List, Detail, Insert, and Update tasks. The following lines (inside the RegisterRoutes static method) define the dynamic data route with a table, followed by an action as a pattern for the four possible actions:

```
routes.Add(new DynamicDataRoute("{table}/{action}.aspx") {
    Constraints = new RouteValueDictionary(new { action =
    "List|Details|Edit|Insert" }),
    Model = DefaultModel
});
```