# # Common CSS classes for creating button groups

| Class | Description |
| :--- | :--- |
| btn-group | Groups two or more buttons on a single line with no padding between them. |
| btn-toolbar | Combines button groups with appropriate padding between groups. |
| btn-group-size | Applies sizing to all buttons in a group. Example: btn-group-lg. |
| btn-group-vertical | Stacks buttons in a group vertically rather than horizontally. |
| btn-group-justified | Makes buttons equal size and span the width of the parent element. |

# ## A basic button group

![](bbox=[0.15, 0.27, 0.44, 0.31])

```
```html
<div class="btn-group">
<asp:Button runat="server" CssClass="btn btn-default" Text="Home" />
<asp:Button runat="server" CssClass="btn btn-default" Text="Cart" />
<asp:Button runat="server" CssClass="btn btn-default" Text="Products" />
<asp:Button runat="server" CssClass="btn btn-default" Text="Contact Us" />
</div>
```
```

# ## A group of justified buttons

![](bbox=[0.15, 0.45, 0.62, 0.49])

```
```html
<div class="btn-group btn-group-justified">
<div class="btn-group"><asp:Button runat="server"
CssClass="btn btn-default" Text="Home" /></div>
...
</div>
```
```

# ## A toolbar with two button groups

![](bbox=[0.15, 0.61, 0.43, 0.65])

```
```html
<div class="btn-toolbar">
<div class="btn-group">
<asp:Button runat="server" CssClass="btn btn-default" Text="Home" />
<asp:Button runat="server" CssClass="btn btn-default" Text="Cart" />
</div>
<div class="btn-group">
<asp:Button runat="server" CssClass="btn btn-default" Text="About" />
<asp:Button runat="server" CssClass="btn btn-default" Text="Contact Us" />
</div>
</div>
```
```

# ## Description

+   - You can use the classes shown above to group associated buttons together.
+   - You can also use button groups to create button dropdowns as shown in figure 10-9.