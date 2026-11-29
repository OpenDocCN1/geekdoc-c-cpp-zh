Notice the /Book/Details/3 request string in the URL of the page. The identifier at the end of the request is received by the Details action method.

# Adding the Edit View

From the controller's point of view, editing a book requires two actions:

+   - When the user selects the Edit link of a book in the list, the book information should be read from the database and displayed in a view that allows editing.

+   - When the user has edited the book's properties, the information submitted should be saved into the database.

The two Edit methods of the BookController class are dedicated to these actions:

```
public ActionResult Edit(int id)
{
    // ...
}
```

```
[HttpPost]
public ActionResult Edit(int id, FormCollection collection)
{
    // ...
}
```

The first Edit method is called when the Edit link of a book is clicked; the second is invoked when the edited book information is submitted. Both methods receive the identifier of the book; the second method receives a FormCollection instance containing the new values for book properties.

Notice the HttpPost attribute decorating the second Edit method. When the form with edited book information is submitted, an HTTP POST is used, and the routing algorithm will forward the request to this Edit method.

Now, implement these methods with the following code:

```
public ActionResult Edit(int id)
{
    var context = new AcmeLibraryDataEntities();
    var book = context.Books.First(b => b.ID == id);
    TempData["context"] = context;
    TempData["book"] = book;
    return View(book);
}
```

```
[HttpPost]
public ActionResult Edit(int id, FormCollection collection)
{
    try
    {
        var context = TempData["context"] as AcmeLibraryDataEntities;
        var book = TempData["book"] as Book;
        if (context != null && book != null)
```