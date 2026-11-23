

```csharp
@{
    ViewBag.Title = "Layout Using Sections";
}

<h2>Layout Using Sections</h2>
Main content here

@section PageNavigation
{
    <div>Navigation defined from the view</div>
    <ul>
        <li>Nav1</li>
        <li>Nav2</li>
        <li>Nav3</li>
    </ul>
}
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1356_0.png)

Running the application now, the content from the view and the layout is merged according to the positions defined by the layout, as shown in Figure 41-6.

> NOTE: Sections aren't used only to place some content within the body of a HTML page; they are also useful to allow the view to place something in the head, for example, metadata from the page.

## Partial Views

Although layouts give an overall definition for multiple pages from the web application, partial views can be used to define content within views. A partial view doesn't have a layout.

Other than that, partial views are similar to normal views. They can also have a model. Partial views use the same base class as normal views.

Following is an example of partial views. Here you start with a model that contains properties for independent collections, events, and menus as defined by the class EventsAndMenus (code file MVCSampleApp/Models/EventsAndMenus.cs):

```csharp
public class EventsAndMenus
{
    public IEnumerable<Event> events = null;
    public IEnumerable<Event> Events
    {
        get
        {
            return events ?? (events = new List<Event>()
            {
                new Event { Id=1, Text="Formula 1 G.P. Abu Dhabi, Yas Marina*",
                    Day=new DateTime(2012, 11, 4) },
                new Event { Id=2, Text="Formula 1 G.P. USA, Austin*",
                    Day = new DateTime(2012, 11, 18) },
                new Event { Id=3, Text="Formula 1 G.P. Brasil, Sao Paulo*",
                    Day = new DateTime(2012, 11, 25) }
            });
        }
    }

    private List<Menu> menus = null;
    public IEnumerable<Menu> Menus
    {
        get
        {
            return menus ?? (menus = new List<Menu>()
            {
                new Menu { Id=1, Text="Baby Back Barbecue Ribs", Price=16.9,
                    Category = "Main" },
                new Menu { Id=2, Text="Chicken and Brown Rice Plaf", Price=12.9,
                    Category="Main" },
                new Menu { Id=3, Text="Chicken Miso Soup with Shitake Mushrooms",
                    Price=6.9, Category="Soup" }
            });
        }
    }
}
```

Using this model, you get into partial views loaded from server-side code followed by partial views that are requested from JavaScript code on the client.

## Using Partial Views from Server-Side Code

In the ViewsDemoController (code file MVCSampleApp/Controllers/ViewsDemoController.cs), the action method UseAPartialView passes an instance of EventsAndMenus to the view:

```csharp
public ActionResult UseAPartialView()
{
    return View(new EventsAndMenus());
}
```

The view is defined to use the model of type EventsAndMenus (code file MVCSampleApp/Views/ViewsDemo/UseAPartialView1.cshtml). A partial view can be shown by using the HTML Helper method Html.Partial. Html.Partial returns an MvcHtmlString. Using the Razor syntax, the string is written as content of the div element. The first parameter of the Partial method accepts the name of the partial view. With the second parameter, the Partial method enables passing a model. If no model is passed, the partial view has access to the same model as the view. Here, the view uses the model of type EventsAndMenus, and the partial view just uses a part of it with the type IEnumerable<Event>:

```razor
@model MVCSampleApp.Models.EventsAndMenus
@{
    ViewBag.Title = "Use a Partial View";
    ViewBag.EventsTitle = "Live Events";
}
<h2>Use a Partial View</h2>
<div>this is the main view</div>
<div>
    @Html.Partial("ShowEvents", Model.Events)
</div>
```

Another way to render a partial view within the view is to use the HTML Helper method Html.RenderPartial, which is defined to return void. This method directly writes the partial view content to the response stream. This way, RenderPartial can be used within a Razor code block.

The partial view is created in a similar way to a normal view. With the Add View dialog, there's a check box that you can check to create a partial view. Using this check box, a layout cannot be assigned because the layout is defined by the view where the partial view is loaded within. Other than that, the partial view can be created in a similar way to normal views. You have access to the model and also to the dictionary that is accessed by using the ViewBag property. A partial view receives a copy of the dictionary to receive the same dictionary data that can be used (code file MVCSampleApp/Views/ViewsDemo/ShowEvents.cshtml):

```razor
@using MVCSampleApp.Models
@model IEnumerable<Event>
<h2>
    @ViewBag.EventsTitle
</h2>
<table>
@foreach (var item in Model)
{
    <tr>
        <td>@item.Day.ToShortDateString()</td>
        <td>@item.Text</td>
    </tr>
}
</table>
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1358_0.png)

FIGURE 41-7

Running the application, the view, partial view, and layout is rendered, as shown in Figure 41-7.

## Returning Partial Views from the Controller

So far the partial view was loaded directly without the interaction with a controller. Controllers can be used as well to return a partial view.

In the following code snippet (code file MVCSampleApp/Controllers/ViewsDemoController.cs), two action methods are defined within the class ViewsDemoController. The first action method UsePartialView2 returns a normal view; the second action method ShowEvents returns a partial view with the Controller method PartialView. The partial view ShowEvents was already created and used previously, which is used here. With the method UsePartialView a model containing the event list is passed to the partial view:

```csharp
public ActionResult UseAPartialView2()
{
    return View();
}

public ActionResult ShowEvents()
{
    ViewBag.EventsTitle = "Live Events";
    return PartialView("ShowEvents", new EventsAndMenus().Events);
}
```

The view UsePartialView2 (code file MVCSampleApp/Views/ViewsDemo/UseAPartialView2.cshtml) invokes the controller by calling the HTML Helper method Html.Action. The action name is ShowEvents and uses the same controller as the view came from. Otherwise other controllers and parameters to the action method can be passed with the Action method:

```razor
@model MVCSampleApp.Models.EventsAndMenus
@{
    ViewBag.Title = "Use a Partial View";
}
<h2>@ViewBag.EventsTitle</h2>
<div>this is the main view</div>
<div>
    @Html.Action("ShowEvents")
</div>
```

## Calling Partial Views from jQuery

Partial views can also be loaded directly from code on the client. In the following code snippet (code file MVCSampleApp/Views/ViewsDemo/UseAPartialView3.cshtml), an event handler is linked to the click event of a button. Inside the click event handler, a GET request is made to the server to request /ViewsDemo/ShowEvents. This request returns a partial view, and the result from the partial view is placed within the div element named events:

```razor
@model MVCSampleApp.Models.EventsAndMenus
@{
    ViewBag.Title = "Use a Partial View";
});
<script>
    $(function () {
        $("#getEvents").click(function () {
            $("#events").load("/Views/Demo/ShowEvents");
        });
    });
</script>
<h2>Use a Partial View</h2>
<div id="getEvents">Get Events</div>
<button id="getEvents">Get Events</button>
<div id="events"></div>
</div>
```

## SUBMITTING DATA FROM THE CLIENT

Until now you used only HTTP GET requests from the client to retrieve HTML code from the server. What about sending form data from the client?

> NOTE Chapter 39 provides behind-the-scenes information on HTTP GET, POST, PUT, and DELETE requests.

To submit form data, the view CreateMenu for the controller SubmitData is created. This view (code file MVCSampleApp/Views/SubmitData/CreateMenu.cshtml) contains an HTML form element that defines what data should be sent to the server. The form method is declared as a HTTP POST request. The input elements that define the input fields all have names that correspond to the properties of the Menu type.

```razor
@{
    ViewBag.Title = "Create Menu";
}
<h2>Create Menu</h2>
<form action="/SubmitData/CreateMenu" method="post">
    <fieldset>
        <legend>Menu</legend>
        <div id="divId">
            <input name="id" />
            <div class="editor-label">
                <label for="Name">Name</label>
            </div>
            <div class="editor-field">
                <input class="text-box" id="Name" name="Name" />
                <span class="field-validation-valid"></span>
            </div>
        </div>
        <div class="editor-label">
            <label for="Price">Price</label>
        </div>
        <div class="editor-field">
            <input class="text-box" id="Price" name="Price" />
        </div>
        <div class="editor-label">
            <label for="Category">Category</label>
        </div>
        <div class="editor-field">
            <input class="text-box" id="Category" name="Category" />
        </div>
        <input type="submit" value="Submit" />
    </fieldset>
</form>
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1359_0.png)

Figure 41-8 shows the opened page within the browser.

Within the SubmitData controller (code file MVCSampleApp/Controllers/SubmitDataController.cs) two CreateMenu action methods are created: one for a HTTP GET request and another for a HTTP POST request. With C# having different methods with the same name, it's required that the parameter numbers or types are different. Of course, this requirement is the same with action methods. Action methods also need to differ with

FIGURE 41-8

