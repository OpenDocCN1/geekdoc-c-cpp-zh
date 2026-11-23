```
[HttpPost]
public IActionResult CreateMenu(int id, string text, double price,
DateTime date, string category)
{
var m = new Menu
{
Id = id,
Text = text,
Price = price,
Date = date,
Category = category
};
ViewBag.Info = $"menu created: {m.Text}, Price: {m.Price}, " +
$"date: {m.Date}, category: {m.Category}";
return View("Index");
}
```

To display the result, just the value of the ViewBag.Info is shown (code file MVCSampleApp/Views/SubmitData/Index.cshtml):
@ViewBag.Info

# Model Binder

Instead of using multiple parameters with the action method, you can also use a type that contains properties that match the incoming field names (code file MVCSampleApp/Controllers/SubmitDataController.cs):

```
[HttpPost]
public IActionResult CreateMenu2(Menu menu)
{
ViewBag.Info = $"menu created: {menu.Text}, Price: {menu.Price}, " +
$"date: {menu.Date}, category: {menu.Category}";
return View("Index");
}
```

When the user submits the data with the form, a CreateMenu method is invoked that shows the Index view with the submitted menu data, as shown in Figure 31-8.

![](bbox=[0.15, 0.62, 0.79, 0.89])

FIGURE 31-8