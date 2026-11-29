

```
{
    book.Author = collection["Author"];
    book.Title = collection["Title"];
    book.ISBN = collection["ISBN"];
    DateTime published;
    if (DateTime.TryParse(collection["Published"], out published))
    {
        book.Published = published;
    }
    book.Publisher = collection["Publisher"];
    context.SaveChanges();
    context.Dispose();
}
return RedirectToAction("Index");
}
catch
{
    return View();
}
}
```

The first method reads the selected book from the database — exactly the same way as the Details method does — and passes it to the view returned. However, it stores the context and book variables into the TempData collection so that those can be retrieved in the second edit method. The reason behind this activity is that the context and the book instances can be reused later when saving the information back to the database.

The second method extracts the context and the book information from the TempData collection and changes each book property according to the values stored in the collection passed to the method. The data context is notified every time a book property is set, so the SaveChanges method recognizes that the book instance should be saved back to the database, and persists it. You do not need the context instance any more for this operation, so it is disposed. After the successful save operation, the user is redirected to the page with the list of books.

You still need to create the Edit view. Use the Add View context menu command from the code editor within any of the Edit methods. This time, name the view Edit, and select the Edit content type in the View content dialog. Listing 18-13 shows the source code of the new view created in the Book folder.

### LISTING 18-13: Book/Edit.aspx

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage<AcmeLibrary.Models.Book>" %>
<asp:Content ID="Content1" ContentPlaceHolderID="TitleContent" runat="server">
    Edit
</asp:Content>
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
    <h2>
        Edit
    </h2>
<% using (Html.BeginForm()) { %>
<%: Html.ValidationSummary(true) %>
<fieldset>
<legend>Fields</legend>
<div class="editor-label">
<%: Html.LabelFor(model => model.Id) %>
</div>
<div class="editor-field">
<%: Html.EditorFor(model => model.Id) %>
<%: Html.ValidationMessageFor(model => model.Id) %>
</div>
<div class="editor-label">
<%: Html.LabelFor(model => model.Author) %>
</div>
<div class="editor-field">
<%: Html.TextBoxFor(model => model.Author) %>
<%: Html.ValidationMessageFor(model => model.Author) %>
</div>
<div class="editor-label">
<%: Html.LabelFor(model => model.Title) %>
</div>
<div class="editor-field">
<%: Html.TextBoxFor(model => model.Title) %>
<%: Html.ValidationMessageFor(model => model.Title) %>
</div>
<div class="editor-label">
<%: Html.LabelFor(model => model.ISBN) %>
</div>
<div class="editor-field">
<%: Html.TextBoxFor(model => model.ISBN) %>
<%: Html.ValidationMessageFor(model => model.ISBN) %>
</div>
<div class="editor-label">
<%: Html.LabelFor(model => model.Published) %>
</div>
<div class="editor-field">
<%: Html.EditorFor(model => model.Published,
String.Format("{0:g}", Model.Published)) %>
<%: Html.ValidationMessageFor(model => model.Published) %>
</div>
<div class="editor-label">
<%: Html.LabelFor(model => model.Publisher) %>
</div>
<div class="editor-field">
<%: Html.TextBoxFor(model => model.Publisher) %>
<%: Html.ValidationMessageFor(model => model.Publisher) %>
</div>
<p>
<input type="submit" value="Save" />
</p>
</fieldset>
<% } %>
<div>
    <%= Html.ActionLink("Back to List", "Index") %>
</div>
</asp:Content>
```

Code file [Book/Edit.aspx] available for download at Wrox.com

The Edit view is as simple as the Details and List views discussed previously. Each attribute of the book has three associated HTML tags: one for the label, another one for the input field to edit the attribute, and a third one to validate the field content. You will learn about field validation later in this chapter.

The Id field is bound to an Identity column in the database, so its value is automatically generated at the SQL Server side. You do not need this field, so you can remove the associated HTML tags from the view. Also, you can rename the <legend> tag from “Fields” to “Book Attributes.”

Figure 18-20 shows the Edit view in action after running your application and selecting the Edit link of a book from the list.

![](img/82380937858cf194794c233587bd3c1e_826_0.png)

### FIGURE 18-20: Editing a book

## Adding the Create View

Similar to the Edit view, the Create view has also two actions in the controller class:

```
public ActionResult Create()
{
    // ...
}

[HttpPost]
public ActionResult Create(FormCollection collection)
{
    // ...
}
```

Their semantics resemble the Edit actions. The first method is called when you are about to provide the view for editing a new Book entry. The second is invoked when the new Book instance is to be saved into the database. You can use the following code to define the body of these action methods:

```
public ActionResult Create()
{
    var context = new AcmeLibraryDataEntities();
    var book = new Book
    {
        Author = "Author",
        Title = "(Title)",
        ISBN = "(ISBN)",
    };
    context.AddToBooks(book);
    TempData["context"] = context;
    TempData["book"] = book;
    return View(book);
}

[HttpPost]
public ActionResult Create(FormCollection collection)
{
    return Edit(-1, collection);
}
```

You can see that the implementation of Create action methods is very similar to the Edit methods. Actually, the second Create method reuses the appropriate Edit method, passing the collection and -1 as a placeholder of the id parameter that is unused within Edit.

The first Create method simply creates a new Book instance, initializes a few fields, and adds it to the context. The context and book variables are put into the TempData collection as they are utilized in the Edit method called from the second Create method.

You could probably now guess how to generate the Create view. Use the Add View context menu command while your cursor is within one of the Create methods. Name the view Create and choose Create in the “View content” combo box. The code for the Create view will be almost exactly the same as for Edit (as shown in Listing 18-13). However, the value attribute of the Submit button is set to “Create” (it’s “Save” in the Edit.aspx file).

Remove the HTML tags related to the Id field and change the <legend> tag to “New Book Attributes.” You can now run your application. Click the Create New link at the bottom of the book list and edit the attributes of a new book, as shown in Figure 18-21.

![](img/82380937858cf194794c233587bd3c1e_828_0.png)

### FIGURE 18-21: Create a new book

When you click the Create button, the new book will be added to the list of books.

## Adding the Delete View

Now that you have worked with the Create and Edit views, there is no surprise that the BookController class has two Delete actions. Copy the following code into the Delete action methods:

```
public ActionResult Delete(int id)
{
    var context = new AcmeLibraryDataEntities();
    var book = context.Books.First(b => b.Id == id);
    TempData["context"] = context;
    TempData["book"] = book;
    return View(book);
}

[HttpPost]
public ActionResult Delete(int id, FormCollection collection)
{
    try
    {
        var context = TempData["context"] as AcmeLibraryDataEntities;
        var book = TempData["book"] as Book;
        if (context != null && book != null)
        {
            context.DeleteObject(book);
            context.SaveChanges();
            context.Dispose();
        }
        return RedirectToAction("Index");
    }
    catch
    {
        return View();
    }
}
```

The first Delete action is used when the book information is about to be shown in a view where the user can confirm the delete operation. The second Delete action is invoked when the operation is confirmed. Now, you can most likely figure out how these methods work without any further explanation.

Use the Add View command invoked from within one of the Delete methods and use Delete both for the view name and for the View content selection. The structure of the generated Delete.aspx file resembles to the Details.aspx file. You do not need to display all book attributes in the confirmation page. Let's keep only the Author, Title, and ISBN fields. Remove the HTML tags associated with other fields. Your Delete view should look like the code in Listing 18-14.

### LISTING 18-14: Book/Delete.aspx

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Views/Shared/Site.Master" Inherits="System.Web.Mvc.ViewPage<AcmeLibrary.Models.Book>" %>

<asp:Content ID="Content1" ContentPlaceHolderID="TitleContent" runat="server">
Delete
</asp:Content>
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
<h2>
Delete
</h2>
<h3>
Delete
</h3>
Are you sure you want to delete this book?
<fieldset>
<legend>Fields</legend>
<div class="display-label">Author</div>
```

