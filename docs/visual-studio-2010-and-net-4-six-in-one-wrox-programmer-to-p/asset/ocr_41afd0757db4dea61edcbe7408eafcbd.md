```
LISTING 18-11 (continued)

<td><%: Item.ISBN %></td>
<td><%: String.Format("{0:g}", Item.Published) %></td>
<td><%: Item.Publisher %></td>
</tr>
<% } %>
</table>
<p>
<%= Html.ActionLink("Create New", "Create") %>
</p>
</asp:Content>

Code file [Book/Index.aspx] available for download at Wrox.com
```

As you can see, the code is very simple. The list is represented by an HTML `<table>`, where the first column contains links for the available actions like Edit, Details, and Delete.

Select the AcmeLibrary project in Solution Explorer. Build and run the project by pressing Ctrl+F5. When the application starts, it goes to the home page. Append the Book/Index request path to the current URL in your browser's address line to navigate to the list of books. Figure 18-16 shows the page with an empty list of books.

![](bbox=[0.09, 0.5, 0.61, 0.8])

FIGURE 18-16: The empty list of books

The page is currently not available from the home page of the application, but you can easily put a link there by modifying the Site.Master file. Insert the following line between the two existing links in the `<ul id="menu">` tag:

```
<li><%= Html.ActionLink("Book", "Index", "Book") %></li>
```