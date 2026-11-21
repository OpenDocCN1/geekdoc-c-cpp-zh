# Common CSS classes for working with images

| Class | Description |
| :--- | :--- |
| img-rounded | Gives an image rounded corners. |
| img-circle | Makes an image appear circular. |
| img-thumbnail | Puts a small border around an image. |
| img-responsive | Makes an image scale relative to the element that contains it. |

# Img elements styled with various shapes

![](bbox=[0.15, 0.265, 0.76, 0.33])

```
```html
<img src="Images/MurachLogo.jpg" class="img-rounded" />
<img src="Images/MurachLogo.jpg" class="img-circle" />
<img src="Images/MurachLogo.jpg" class="img-thumbnail" />
```
```

# Common CSS classes for working with ordered and unordered lists

| Class | Description |
| :--- | :--- |
| list-unstyled | Removes the default styling from the list and the left margin from the items in a list. |
| list-inline | Makes the items in a list display in a horizontal line. |

# An unordered list element with default styling removed

![](bbox=[0.15, 0.54, 0.28, 0.58])

```
```html
<ul class="list-unstyled">
    <li>C#</li>
    <li>Visual Basic</li>
</ul>
```
```

# A BulletedList control styled to display inline

![](bbox=[0.15, 0.685, 0.42, 0.715])

```
```html
<asp:BulletedList runat="server" CssClass="list-inline">
    <asp:ListItem>HTML</asp:ListItem>
    <asp:ListItem>JavaScript</asp:ListItem>
    <asp:ListItem>jQuery</asp:ListItem>
    <asp:ListItem>ASP.NET</asp:ListItem>
</asp:BulletedList>
```
```

# Description

+   * The Bootstrap image classes let you control the appearance and size of an image.
+   * The Bootstrap list classes make it easy to change how the items in an ordered list, unordered list, and bulleted list are displayed.