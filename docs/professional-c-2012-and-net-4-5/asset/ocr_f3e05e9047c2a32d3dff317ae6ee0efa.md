```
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

![](bbox=[0.56, 0.08, 0.93, 0.34])

Running the application now, the content from the view and the layout is merged according to the positions defined by the layout, as shown in Figure 41-6.

> NOTE: Sections aren't used only to place some content within the body of a HTML page; they are also useful to allow the view to place something in the head, for example, metadata from the page.

# Partial Views

Although layouts give an overall definition for multiple pages from the web application, partial views can be used to define content within views. A partial view doesn't have a layout.

Other than that, partial views are similar to normal views. They can also have a model. Partial views use the same base class as normal views.

Following is an example of partial views. Here you start with a model that contains properties for independent collections, events, and menus as defined by the class EventsAndMenus (code file MVC SampleApp/Models/EventsAndMenus.cs):

```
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
```