> from the generic version, which states that the model will be an IEnumerble collection of Product objects. This in turn exposes a Model property with that type. You can still pass the wrong type of item to the view from the controller. In the case of a strongly typed view, this results in a run-time exception.

Each of the properties of the products is HTML encoded before it is rendered using the Encode method on the Html helper property. This prevents common issues with malicious code injected into the application masquerading as valid user data. ASP.NET MVC can take advantage of the `<% ... %>` markup, which uses a colon in the place of the equals sign in ASP.NET 4 to more easily perform this encoding. Here is the same snippet again taking advantage of this technique:

# HTML

```
<% foreach (var item in Model) { %>
    <tr>
        <!--- ... --->
        <td><%: item.ProductID %><</td>
        <td><%: item.Name %><</td>
        <!--- ... --->
    </tr>
<% } %>
```

In addition to the Encode method, one other Html helper method is used by this view: the ActionLink helper. This method emits a standard HTML anchor tag designed to trigger the specified action. Two forms are in use here. The simplest of these is the one designed to create a new Product record:

# HTML

```
<p>
    <% = Html.ActionLink("Create New", "Create") %>
</p>
```

The first parameter is the text that will be rendered inside the anchor tag. This is the text that will be presented to the user. The second parameter is the name of the action to trigger. Because no controller has been specified, the current controller is assumed. The more complex use of ActionLink is used to render the edit and