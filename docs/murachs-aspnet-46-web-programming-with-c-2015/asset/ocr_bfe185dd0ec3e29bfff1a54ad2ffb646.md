# The beginning of a ListView control with two columns

| Name | ShortDescription | Category | UnitPrice | OnHand |
|---|---|---|---|---|
| Austin Powers | Austin Powers costume | Costumes | 79.9900 | 25 |
| Black Light | Black light with base | Special Effects | 19.9900 | 200 |
| Darth Vader Mask | The legendary Darth Vader | Masks | 19.9900 | 100 |
| Deranged Cat | 20" Ugly cat | Props | 19.9900 | 45 |

# The Layout and Group templates for the control

```
<asp:ListView ID="ListView1" runat="server" DataSourceID="SqlDataSource1" GroupItemCount="2">
<LayoutTemplate>
<table runat="server">
<tr runat="server">
<td runat="server">
<table id="groupPlaceholderContainer" class="table">
<tr id="groupPlaceholder" runat="server"></tr>
</table>
</td>
</tr>
..
</table>
</LayoutTemplate>
<GroupTemplate>
<tr id="itemPlaceholderContainer" runat="server">
<td id="itemPlaceholder" runat="server">
</td>
</tr>
</GroupTemplate>
<ItemTemplate>
.
.
</ItemTemplate>
</asp:ListView>
```

# Description

+   - You can use the Group template to display items in two or more columns. Then, the Group template replaces the element in the Layout template that has the ID “groupPlaceholder,” and the Group template contains an element with the ID “itemPlaceholder” that’s replaced by the Item template.
+   - To determine the number of columns in the group, you set the GroupItemCount property of the ListView control.
+   - The easiest way to create a Group template is to select the Tiled layout from the Configure ListView dialog box. Then, a group with three columns is created, and you can modify the aspx code to format the control any way you like.