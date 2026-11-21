# CSS classes and an HTML5 data attribute for creating button dropdowns

| Class | Description |
|---|---|
| dropdown-toggle | Applies styling to a button that will function as a dropdown. |
| dropdown-menu | Applies styling to an unordered list that contains the items in the dropdown. |
| divider | Applies styling to a list item that acts as a divider between other items. |
| dropup | Makes the list items drop up rather than down. |
| caret | Displays a caret. |
| Attribute | Description |
| data-toggle | If set to “dropdown”, makes a button dropdown. |

# A button dropdown

![](bbox=[0.152, 0.312, 0.332, 0.412])

```
<div class="btn-group">
    <asp:LinkButton runat="server"
        CssClass="btn btn-default dropdown-toggle" data-toggle="dropdown">
        Products&nbsp;<span class="caret"></span></asp:LinkButton>
    <ul class="dropdown-menu">
        <li><a href="Masks.aspx">Masks</a></li>
        <li><a href="Costumes.aspx">Costumes</a></li>
    </ul>
</div>
```

# A split button dropdown

![](bbox=[0.152, 0.582, 0.282, 0.632])

```
<div class="btn-group">
    <asp:Button runat="server" CssClass="btn btn-default" Text="Products" />
    <asp:LinkButton runat="server"
        CssClass="btn btn-default dropdown-toggle" data-toggle="dropdown">
        <span class="caret"></span></asp:LinkButton>
    <ul class="dropdown-menu">...</ul>
</div>
```

# Description

+   - You can use the classes and attribute shown above to create a *button dropdown*, which is a button that displays a menu of links when clicked.
+   - To create a button dropdown, you must code the button in a button group, along with a list that includes the items to be displayed in the menu.
+   - To include a caret on a dropdown button, you must use a LinkButton or HyperLink control.