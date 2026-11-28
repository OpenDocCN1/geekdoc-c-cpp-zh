master pages in Chapter 6, Enhancing Views with HTML Helpers and Master Pages, on page 127).

Here is a snippet of the code the view wizard generates:

```
<table>
<tr>
<th></th>
<td>
Completed
</td>
</tr>
<tr>
<th>
Title
</th>
</tr>
</tr>
<% foreach (var item in Model) { %>
<tr>
<td>
<%= Html.ActionLink("Edit", "Edit", new { /* id=item.PrimaryKey / */ }) %> |
<%= Html.ActionLink("Details", "Details", new { /* id=item.PrimaryKey / */ }) %> |
<%= Html.ActionLink("Delete", "Delete", new { /* id=item.PrimaryKey / */ }) %>
</td>
<td>
<%= Html.Encode(item.Completed) %>
</td>
<td>
<%= Html.Encode(item.Title) %>
</td>
</tr>
<% } %>
</table>
```

The view here simply iterates over the model, in this case a List<todo>, and renders its contents. Note that MVC builds up all the correct headings and properties for you, but as of this release, it never automatically determines your ID key. In one of the following examples, we'll need to tweak the commented-out code to get it to work. For now, however, this works for our purposes of displaying the todo items. If you are using Visual Studio 2010 and .NET 4.0, there is a different syntax for enclosing the HTML helpers that you'll see in the view:

```
<%= // .NET 3.5 syntax %>
<%: // .NET 4.0 syntax %>
```

This new syntax available to .NET 4.0 applications will automatically encode the contents as HTML, which will protect your site from cross-site scripting. We'll talk more about this in Section 11.1, Preventing Cross-Site Scripting, on page 231.