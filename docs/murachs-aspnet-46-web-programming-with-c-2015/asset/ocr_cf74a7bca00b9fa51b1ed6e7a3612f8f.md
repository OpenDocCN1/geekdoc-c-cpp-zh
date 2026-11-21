# # A GridView control that provides for updating a table

| CategoryID | ShortName | LongName | | |
|---|---|---|---|---|
| costumes | Costumes | Costumes | Edit | Delete |
| fx | FX | Special Effects | Edit | Delete |
| masks | Masks | Masks | Update | Cancel |
| props | Props | Props | Edit | Delete |

# # The aspx code for the GridView control shown above

```
<asp:GridView ID="GridView1" runat="server" AutoGenerateColumns="False"
DataSourceID="SqlDataSource1" DataKeyNames="CategoryID">
<Columns>
<asp:BoundField DataField="CategoryID" HeaderText="ID"
ReadOnly="True" SortExpression="CategoryID">
<ItemStyle Width="100px" />
</asp:BoundField>
<asp:BoundField DataField="ShortName" HeaderText="Short Name"
SortExpression="ShortName">
<ItemStyle Width="150px" />
</asp:BoundField>
<asp:BoundField DataField="LongName" HeaderText="Long Name"
SortExpression="LongName">
<ItemStyle Width="200px" />
</asp:BoundField>
<asp:CommandField ButtonType="Button" ShowEditButton="True"
CausesValidation="False" />
<asp:CommandField ButtonType="Button" ShowDeleteButton="True"
CausesValidation="False" />
</Columns>
</asp:GridView>
```

# # Basic properties of the GridView control

| Property | Description |
|---|---|
| DataSourceID | The ID of the data source to bind to. |
| DataKeyNames | The names of the primary key columns
separated by commas. |
| AutoGenerateColumns | Specifies whether the control's columns
should be automatically generated. |
| SelectedIndex | Specifies the row to be initially selected. |

# # Description

+   - The GridView control displays data from a data source in a row and column format.
+   The data is rendered as an HTML table.
+   - To create a GridView control, drag the GridView icon from the Data group of the
+   Toolbox.
+   - To bind a GridView control to a data source, use the smart tag menu's Choose Data
+   Source command.