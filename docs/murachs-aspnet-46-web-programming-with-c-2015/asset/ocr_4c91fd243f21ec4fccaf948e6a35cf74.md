# The PostBackUrl property of the Button control

| Property | Description |
|---|---|
| PostBackUrl | Specifies the URL of the page that should be requested when the user clicks the button. |

# Members of the Page class used with cross-page posting

| Property | Description |
|---|---|
| PreviousPage | Returns a Page object that represents the previous page. |
| Method | Description |
| FindControl(id) | Returns a Control object with the specified id. You must cast the Control object to a specific control before you can work with it. |

# The aspx code for a button that posts to a different page

```
```
<asp:Button ID="btnCart" runat="server" Text="Go to Cart" CausesValidation="False" PostBackUrl="~/Cart.aspx" />
```
```

# How to use the FindControl method to get data from another page

```
```
if (PreviousPage != null) {
TextBox txtQuantity =
(TextBox) PreviousPage.FindControl("txtQuantity");
lblQuantity.Text = txtQuantity.Text;
}
```
```

# How to use a custom property to get data from a previous page

# Code that sets a property in the previous page

```
```
public string QuantityText {
get { return this.txtQuantity.Text; }
}
```
```

# A PreviousPageType directive in the new page

```
```
<%@ PreviousPageType VirtualPath="~/Order.aspx" %>
```
```

# Code in the new page that gets the value from the property

```
```
if (PreviousPage != null)
lblQuantity.Text = PreviousPage.QuantityText;
```
```

# Description

+   - Cross-page posting lets you use the PostBackUrl property of a button to specify the page that should be requested when the user clicks the button.
+   - When you post to another page, the previous page is available via the PreviousPage property. Then, you use the FindControl method or custom properties to retrieve data entered by the user.
+   - If you use custom properties, you must set the PreviousPageType directive right below the Page directive at the top of the aspx file.

Figure 4-6 How to use cross-page posting