# The beginning of a ListView control with two columns

![](bbox=[0.153, 0.113, 0.663, 0.246])

# The Layout and Group templates for the control

```
<asp:ListView ID="ListView1" runat="server" DataSourceID="SqlDataSource1"
    GroupItemCount="2">
    <LayoutTemplate>
        <table runat="server">
            <tr runat="server">
                <td id="groupPlaceholderContainer" runat="server"
                    id="groupPlaceholder" runat="server"></td>
            </tr>
        </table>
    </LayoutTemplate>
    <GroupTemplate>
        <tr id="itemPlaceholderContainer" runat="server">
            <td id="itemPlaceholder" runat="server"></td>
        </tr>
    </GroupTemplate>
    <ItemTemplate>
        ...
    </ItemTemplate>
</asp:ListView>
```

# Description

+   - You can use the Group template to display items in two or more columns. Then, the Group template replaces the element in the Layout template that has the ID "group-Placeholder," and the Group template contains an element with the ID "itemPlace-holder" that's replaced by the Item template.
+   - To determine the number of columns in the group, you set the GroupItemCount attribute of the ListView control.
+   - The easiest way to create a Group template is to select the Tiled layout from the Configure ListView dialog box. Then, a group with three columns is created, and you can modify the aspx code to format the control any way you like.