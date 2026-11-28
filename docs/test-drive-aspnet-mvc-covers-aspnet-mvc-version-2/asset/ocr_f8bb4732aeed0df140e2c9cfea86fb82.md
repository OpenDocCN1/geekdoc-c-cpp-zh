The following is the controller code to get the test to pass:

```
Download gettingorganized/TodoController.cs
// GET: /Todo/Delete/{name of todo}
public ActionResult Delete(string title)
{
    Todo.ThingsToBeDone.
    RemoveAll(todo => todo.Title == title);
    return RedirectToAction("Index");
}
```

Note that MVC's default signature for the Delete() action has the [HttpPost] attribute—you'll need to remove this for the page to work. You'll also need to replace the FormCollection with the Title of the todo. Finally, you'll modify the link to the Delete() action on the Index.aspx view. We can do this by changing the following line:

```
Download gettingorganized/Index.aspx
<%= Html.ActionLink("Delete", "Delete", new { item.Title },
new { onclick="return confirm("Are you sure you want to delete this?");" }) %>
```

Here we use the ActionLink() method on HTML to generate a link to the Delete() action. The final parameter of ActionLink() lets us set HTML attributes on the element, such as style and class.

Notice how the link's last parameter is passed a new { item.Title }. This uses a .NET 3.0 feature called anonymous types. Essentially, you are passing in a new class with a property Title that has the value of item.Title. Anonymous types provide a simple way to create objects we'll only ever use once. We'll use anonymous types throughout this book and in particular when using HTML helper methods.

Because we don't want people just deleting by accident, we add the onclick attribute. This prompts users with a confirmation box before it submits the HTTP GET request by adding the code new { onclick="return confirm("Are you sure?");" }. Here's a look at the modified Index.aspx code:

```
Download gettingorganized/Index.aspx
Line 1 <table>
2 <tr>
3 <th><th>
4 <th>Completed</th><th>
5 <th>Title</th><th>
</tr>
```