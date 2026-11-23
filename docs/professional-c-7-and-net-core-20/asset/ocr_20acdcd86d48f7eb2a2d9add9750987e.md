```
<td>@item.Day.ToShortDateString()</td>
<td>@item.Text</td>
</tr>
</table>
```

When you run the application, the view, partial view, and layout are rendered, as shown in Figure 31-5.

![](bbox=[0.15, 0.19, 0.76, 0.55])

FIGURE 31-5

# Returning Partial Views from the Controller

So far, the partial view has been loaded directly without the interaction with a controller, but you can also use controllers to return a partial view.

In the following code snippet, two action methods are defined within the class ViewsDemoController. The first action method UsePartialView2 returns a normal view; the second action method ShowEvents returns a partial view using the base class method PartialView. The partial view ShowEvents was already created and used previously, and it is used here. With the method PartialView a model containing the event list is passed to the partial view (code file MvcSampleApp/Controllers/ViewDemoController.cs):

```
public ActionResult UsePartialView2() => View();
public ActionResult ShowEvents()
{
    ViewBag.EventsTitle = "Live Events";
    return PartialView("_Events", Events);
}
```

When the partial view is offered from the controller, the partial view can be called directly from client-side code. The following code snippet makes use of the fetch API for the download from the server. jQuery: An event handler is linked to the click event of a button. Inside the event handler, a GET request is made