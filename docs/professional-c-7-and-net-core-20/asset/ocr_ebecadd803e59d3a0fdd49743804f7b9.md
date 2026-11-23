Helper, and the Tag Helper creates table, tr, th, and td elements dynamically. Information what should be created is done using reflection. Similar functionality like this can be implemented in view components as well, and the view helpers can be used with a Tag Helper. This section goes into detail about creating more complex Tag Helpers and using the TagBuilder class to dynamically create HTML elements.

![](bbox=[0.14, 0.16, 0.67, 0.5])

FIGURE 31-13

> NOTE Reflection is explained in Chapter 16.

For this sample, the controller implements the method CustomTable to return a view with a list of Menu objects (code file MvcSampleApp/Controllers/TagHelpersController.cs):

```
public IActionResult CustomTable() => View(GetSampleMenus());

private IList<Menu> GetSampleMenus() =>
    new List<Menu>()
    {
        new Menu
        {
            Id = 1,
            Text = "Schweinsbraten mit Knödel und Sauerkraut",
            Price = 8.5,
            Date = new DateTime(2018, 10, 5),
            Category = "Main"
        },
        new Menu
        {
            Id = 2,
            Text = "Rindäpfelgulasch mit Tofu und Gebäck",
            Price = 8.5,
            Date = new DateTime(2018, 10, 6),
```