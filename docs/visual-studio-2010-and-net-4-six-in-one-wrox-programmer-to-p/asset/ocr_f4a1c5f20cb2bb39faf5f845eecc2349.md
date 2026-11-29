+   - Edit — A view to edit the details (attributes) of an item.
+   - Empty — An empty view that you must manually edit after its skeleton has been generated.
+   - List — A view listing the model items in a collection.

Select List, because you are going to create a view that lists books in the database.

The “Select master page” checkbox allows you to define the master page attributes (that is, which master page to use, and the identifier of the content placeholder the view will be nested in). Leave the checkbox checked, and also leave the master page attributes with their default values.

You can check the “Create a partial view (.aspx)” checkbox to create a view as an ASP.NET user control, but for now, uncheck this option.

When you click the Add button, the view is generated for you, and it is automatically put into the Book folder under Views, according to the controller action. Listing 18-11 shows the generated source code of the view.

# LISTING 18-11: Book/Index.aspx

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage<IEnumerable<ApressLibrary.Models.Book>>" %>
<%:Content ID="Content1" ContentPlaceHolderID="TitleContent" runat="server" %>
Index
</asp:Content>
<%:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server" %>
<h2>
    Index
</h2>
<table>
    <tr>
        <th></th>
        <th><%:Html.ActionLink("Edit", "Edit", new { id=item.Id }) %></th>
        <%: Html.ActionLink("Details", "Details", new { id=item.Id }) %>
        |
        <%: Html.ActionLink("Delete", "Delete", new { id=item.Id }) %>
    </td>
    </tr>
</table>
<td><%: item.Id %></td>
<td><%: item.Author %></td>
<td><%: item.Title %></td>
```