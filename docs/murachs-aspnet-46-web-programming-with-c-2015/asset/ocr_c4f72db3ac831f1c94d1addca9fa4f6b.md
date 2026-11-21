# A generated EditItem template as displayed in a browser window

![](bbox=[0.155, 0.105, 0.405, 0.255])

# The aspx code for the EditItem template shown above

```
<EditItemTemplate>
    ProductID:
    <asp:Label ID="ProductIDLabel1" runat="server"
        Text='<%# Eval("ProductID") %>' />
    <br />
    Name:
    <asp:TextBox ID="NameTextBox" runat="server"
        Text='<%# Bind("Name") %>' />
    <br />
    ShortDescription:
    <asp:TextBox ID="ShortDescriptionTextBox" runat="server"
        Text='<%# Bind("ShortDescription") %>' />
    <br />
    .
    .
    .
    .
    .
    <asp:LinkButton ID="UpdateButton" runat="server"
        CausesValidation="True" CommandName="Update" Text="Update" />&nbsp;
    <asp:LinkButton ID="UpdateCancelButton" runat="server"
        CausesValidation="False" CommandName="Cancel" Text="Cancel" />
</EditItemTemplate>
```

> The code generated for the LongDescription, CategoryID, ImageFile, UnitPrice, and OnHand columns is similar to the code generated for the ShortDescription column.

# Description

+   - The EditItem template determines how the FormView control is rendered in Edit mode. It includes a text box for each editable bound column in the data source. The Text attribute for each text box uses a binding expression that binds the text box to its data source column.
+   - The EditItem template also includes Update and Cancel buttons.
+   - The InsertItem template is similar to the EditItem template. It determines how the FormView control is rendered in Insert mode.