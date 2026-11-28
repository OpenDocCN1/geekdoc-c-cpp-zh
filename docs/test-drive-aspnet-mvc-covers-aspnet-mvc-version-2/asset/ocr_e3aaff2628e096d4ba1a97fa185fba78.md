```
public int Id { get; set; }
public Topic Topic { get; set; }
public string Name { get; set; }
}
```

The Thought model has three properties: Id, Topic, and Name. It also has a static list of Thoughts filled with some sample data. With a Thought defined, we can now try to make the test pass:

> Download workingWithControllers/ThoughtController.cs

```
public class ThoughtController : Controller
{
    // GET: /Thought/
    public ActionResult Index()
    {
        ViewData.Model = Thought.Thoughts;
        return View();
    }
}
```

Similar to previous lists (such as Topic and Todo), we assign the collection List<Thought> to the ViewData.Model. On to rendering a view for this action. This time we'll use a templated view instead of generating another strongly typed view.

Templated views are added to the Views/Shared directory. If you're familiar with Rails, they act as a type of scaffolding, allowing us to get a page up and running with basic information. For our example, we'll be creating an Index.aspx in the Shared directory for our Index() action to use. If we want to build a strongly typed view later, MVC will simply ignore the file in the Shared directory.

Let's look at a snippet of the Index.aspx templated view:

> Download workingWithControllers/Shared/Index.aspx

```
Line 1
<h2>Index</h2>
<table>
    <% var modelList = (IEnumerable) Model; %>
    <% foreach (var item in modellist) { %>
5   <tr>
    <td>
        <% ViewData["item"] = item; %>
        <%= Html.Display("item") %>
    </td>
</tr>
10  <% } %>
</table>
```