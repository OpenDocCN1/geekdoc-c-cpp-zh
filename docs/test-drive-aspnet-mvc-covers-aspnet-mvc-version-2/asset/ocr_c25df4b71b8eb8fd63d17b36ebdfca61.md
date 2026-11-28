This is very similar to the Create() test except for some string name changes. Next, let's create a signature for Edit(string oldTitle, Todo todo). The reason we'll use the variable name oldTitle instead of just title will become obvious in our next step when we modify Edit.aspx to work properly. For now we'll just get the test to pass.

```
Download gettingorganized/TodoController.cs
```

```
// POST: /Todo/Edit/somethingToDo
```

```
[HttpPost]
public ActionResult Edit(string oldTitle, Todo item)
{
 try
 {
 Todo.ThingsToBeDone.
 RemoveAll(aTodo => aTodo.Title == oldTitle);
 Todo.ThingsToBeDone.Add(item);

 return RedirectToAction("Index");
 }
 catch
 {
 return View();
 }
}
```

Nothing revolutionary here—we're just finding the Todo in the list, removing it, and then adding the edited item. The trickery comes in the Edit.aspx view where we now need to define another property to use for the oldTitle parameter. It looks something like this:

```
Download gettingorganized/Edit.aspx
```

```
<%= Html.Hidden("oldTitle", Model.Title %>
```

This line generates an <input type="hidden" title="oldTitle" value="Bring Home Bacon" /> in the HTML, allowing us to keep the original title of the Todo item. This prevents confusion with the new edited title, which will be posted as in the action parameter when we click Submit. So long as oldTitle matches the name of the variable in the Edit() method signature, we've ensured we're editing the correct model. Let's look at the results of this last set of tests in the browser.

That completes our first run through MVC using TDD. We've covered the basics of CRUD operations with a few slight modifications, in this case breaking the conventions int id and deleting with an HTTP GET along the way (see the Joe Asks... on page 64). We now have a basic