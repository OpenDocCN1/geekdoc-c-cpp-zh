# Common properties of list controls

| Property | Description |
|---|---|
| SelectedItem | The ListItem object for the selected item, or the ListItem object for the item with the lowest index if more than one item is selected in a list box. |
| SelectedIndex | The index of the selected item, or the index of the first selected item if more than one item is selected in a list box. If no item is selected in a list box, the value of this property is -1. |
| SelectedValue | The value of the selected item, or the value of the first selected item if more than one item is selected in a list box. If no item is selected in a list box, the value of this property is an empty string (""). |

# A common event of all list controls

| Event | Description |
|---|---|
| SelectedIndexChanged | This event is raised when the user selects a different item in a list. |

# The aspx code for a drop-down list

```
```asp
<asp:DropDownList ID="ddlDay" runat="server">
    <asp:ListItem Value="1">Sunday</asp:ListItem>
    <asp:ListItem Value="2">Monday</asp:ListItem>
    <asp:ListItem Value="3">Tuesday</asp:ListItem>
    <asp:ListItem Value="4">Wednesday</asp:ListItem>
    <asp:ListItem Value="5">Thursday</asp:ListItem>
    <asp:ListItem Value="6">Friday</asp:ListItem>
    <asp:ListItem Value="7">Saturday</asp:ListItem>
</asp:DropDownList>
```
```

# C# code that gets the value of the selected item in the drop-down list

```
```csharp
int dayNumber = Convert.ToInt32(ddlDay.SelectedValue);
```
```

# C# code that gets the text for the selected item in the drop-down list

```
```csharp
string dayName = ddlDay.SelectedItem.Text;
```
```

# C# code that uses the SelectedIndexChanged event of the drop-down list

```
```csharp
protected void ddlDay_SelectedIndexChanged(object sender, EventArgs e)
{
    int dayNumber = Convert.ToInt32(ddlDay.SelectedValue);
}
```
```

# Description

+   - The properties of a list control let you get the selected ListItem object, the index of the selected object, or the value of the selected object.