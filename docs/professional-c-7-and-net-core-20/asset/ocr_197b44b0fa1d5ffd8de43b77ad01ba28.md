# Creating Strongly Typed Views

Passing data to views, you've seen the ViewBag in action. There's another way to pass data to a view—pass a model to the view. Using models allows you to create strongly typed views.

The ViewsDemoController is now extended with the action method PassingAModel. The following example creates a new list of Menu items, and this list is passed as the model to the View method of the Controller base class (code file MvcSampleApp/Controllers/ViewsDemoController.cs):

```
```csharp
private IEnumerable<Menu> GetSampleData() {
    new List<Menu> {
        new Menu {
            Id=1,
            Text="Schweinsbraten mit Knödel und Sauerkraut",
            Price=6.9,
            Category="Main"
        },
        new Menu {
            Id=2,
            Text="Rindspfeifergulasch mit Tofu und Gebäck",
            Price=6.9,
            Category="Vegetarian"
        },
        new Menu {
            Id=3,
            Text="Tirocler Bauerngröst'l mit Spiegelei und Krautsalat",
            Price=6.9,
            Category="Main"
        }
    };
}
public ActionResult PassingModel() {
    View(GetSampleData());
}
```
```

When model information is passed from the action method to the view, you can create a strongly typed view. A strongly typed view is declared using the model keyword. The type of the model passed to the view must match the declaration of the model directive. In the following code snippet, the strongly typed view declares the type IEnumerable<Menu>, which matches the model type. Because the model class is defined within the namespace MvcSampleApp.Models, this namespace is opened with the using keyword.

The base class of the view that is created from the .cshtml file derives from the base class RazorPage. With a model in place, the base class is of type RazorPage<TModel>, with the defining code snippet the base class is RazorPage<IEnumerable<Menu>>. This generic property in turn defines a Model property of type IEnumerable<Menu>. With the code snippet, the Model property of the base class is used to iterate through the Menu items.

The menu items are enumerated and displays a list item for every menu (code file MvcSampleApp/ViewsDemo/PassingAModel.cshtml):

```
```razor
@using MvcSampleApp.Models
@model IEnumerable<Menu>
@{
    Layout = null;
}
```
```