A foreach statement defines a Razor code block as well:

```
@foreach(var item in list)
{
    <li>The item name is @item.</li>
}
```

> NOTE Usually text content is automatically detected with Razor, for example, with opening an angle bracket or using parentheses with a variable. There are a few cases in which this does not work. Here, you can explicitly use @: to define the start of text.

# Strongly Typed Views

Using the ViewBag to pass data to views is one way. Another way is passing a model to the view. This allows you to create strongly typed views.

The ViewsDemoController is now extended with the action method PassingModel. Here, a new list of Menu items is created, and this list is passed to the View method of the Controller base class (code file MVC Sample App/Controllers/SubmittingDataController.cs):

```
public ActionResult PassingModel()
{
    var menus = new List<Menu>
    {
        new Menu { Id1, Text="Schweinsbraten mit Knödel und Sauerkraut",
            Price=6.9, Category="Main" },
        new Menu { Id2, Text="Erdäpfelgulasch mit Tofu und Gebäck",
            Price=6.9, Category="Vegetarian" },
        new Menu { Id3, Text="Tiroler Bauerngröstl mit Spiegelei und Krautsalat",
            Price=6.9, Category="Main" }
    };
    return View(menus);
}
```

The information from the action method can be used within the view as a model. The model can be defined in the view with the model keyword as shown in the following code snippet. The model is of type IEnumerable<Menu>. Because the Menu class is defined within the namespace MVC.SampleApp.Models, this namespace is opened with the using keyword. After the model is defined, the Model property that is defined with the abstract base class WebViewModel<TModel> is of the type of the model (code file MVC Sample App/ViewsDemo/PassingModel.cshtml):

```
@using MvcSampleApp.Models
@model Enumerable<Menu>
@{
    Layout = null;
}
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>PassingModel</title>
</head>
<body>
    <div>
@foreach (var item in Model)
{
```