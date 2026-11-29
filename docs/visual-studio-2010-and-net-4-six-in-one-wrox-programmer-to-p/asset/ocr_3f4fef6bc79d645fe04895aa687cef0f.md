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

# LISTING 18-13: Book/Edit.aspx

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
```