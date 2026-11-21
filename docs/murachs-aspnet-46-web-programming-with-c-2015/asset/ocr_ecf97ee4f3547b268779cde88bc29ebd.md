# The Default.aspx file

```
<asp:GridView ID="grdCategories" runat="server"
AutoGenerateColumns="False" DataKeyNames="CategoryID"
DataSourceID="SqlDataSource1"
CssClass="table table-bordered table-condensed"
OnPreRender="grdCategories_PreRender"
OnRowDeleted="grdCategories_RowDeleted"
OnRowUpdated="grdCategories_RowUpdated">
<Columns>
<asp:BoundField DataField="CategoryID" HeaderText="ID"
ReadOnly="True">
<ItemStyle CssClass="col-xs-1" />
</asp:BoundField>
<asp:TemplateField HeaderText="Short Name">
<EditItemTemplate>
<div class="col-xs-11 col-edit">
<asp:TextBox ID="txtGridShortName" runat="server"
MaxLength="15" CssClass="form-control"
Text='<%# Bind("ShortName") %>' /></asp:TextBox>
</div>
<asp:RequiredFieldValidator ID="rfvGridShortName"
runat="server" ControlToValidate="txtGridShortName"
ValidationGroup="Edit" Text="*"
ErrorMessage="Short Name is a required field"
CssClass="text-danger"></asp:RequiredFieldValidator>
</EditItemTemplate>
<ItemTemplate>
<asp:Label ID="lblGridShortName" runat="server"
Text='<%# Bind("ShortName") %>' /></asp:Label>
</ItemTemplate>
<ItemStyle CssClass="col-xs-4" />
</asp:TemplateField>
<asp:TemplateField HeaderText="Long Name">
<EditItemTemplate>
<div class="col-xs-11 col-edit">
<asp:TextBox ID="txtGridLongName" runat="server"
MaxLength="50" CssClass="form-control"
Text='<%# Bind("LongName") %>' /></asp:TextBox>
</div>
<asp:RequiredFieldValidator ID="rfvGridLongName"
runat="server" ControlToValidate="txtGridLongName"
ValidationGroup="Edit" Text="*"
ErrorMessage="Long Name is a required field"
CssClass="text-danger"></asp:RequiredFieldValidator>
</EditItemTemplate>
<ItemTemplate>
<asp:Label ID="lblGridLongName" runat="server"
Text='<%# Bind("LongName") %>' /></asp:Label>
</ItemTemplate>
<ItemStyle CssClass="col-xs-5" />
</asp:TemplateField>
```