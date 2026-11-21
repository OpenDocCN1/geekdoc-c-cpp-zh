# The Data Source Configuration Wizard for binding a drop-down list

![](bbox=[0.153, 0.102, 0.783, 0.479])

# List control properties for data binding

| Property | Description |
|---|---|
| DataSourceID | The ID of the data source to bind the list to. |
| DataTextField | The name of the data source field that should be
displayed in the list. |
| DataValueField | The name of the data source field whose value should
be returned by the SelectedValue property of the list. |

# The aspx code for a drop-down list that's bound to a SQL data source

```
<asp:DropDownList ID="ddlCategory" runat="server"
    AutoPostBack="True" DataSourceID="SqlDataSource1"
    DataTextField="LongName" DataValueField="CategoryID" >
</asp:DropDownList>
```

# Description

+   - You can bind any of the controls that inherit the ListControl class to a data source.
+     That includes the list box control, the drop-down list control, the check box list
+     control, and the radio button list control.
+   - You can use the Data Source Configuration Wizard to select the data source for a
+     list control, the data field to display in the list, and the data value to return for the
+     selected item.
+   - You can also use the DataTextFormatString property of a list control to specify a
+     format string you want to apply to the text that's displayed in the control.