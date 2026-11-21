# The Data Source Configuration Wizard dialog box

![](bbox=[0.16, 0.11, 0.82, 0.51])

# The aspx code for a drop-down list that's bound to a data source

```
<asp:DropDownList ID="ddlProducts" runat="server" AutoPostBack="True" DataSourceID="SqlDataSource1" DataTextField="Name" DataValueField="ProductID"> </asp:DropDownList>
```

# Attributes for binding a drop-down list

| Attribute | Description |
|---|---|
| DataSourceID | The ID of the data source that the drop-down list should be bound to. |
| DataTextField | The name of the data source field that should be displayed in the drop-down list. |
| DataValueField | The name of the data source field whose value should be returned by the SelectedValue property of the drop-down list. |

# Description

+   * You can bind a drop-down list to a data source so the list automatically displays data retrieved by the data source.
+   * You can use the Data Source Configuration Wizard dialog box to configure the data binding for a drop-down list. To display this dialog box, select the Choose Data Source command from the list's smart tag menu.
+   * Alternatively, you can use the Properties window or edit the aspx code directly to set the data binding attributes for a drop-down list.