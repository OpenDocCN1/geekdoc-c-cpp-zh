# The critical code of the Default.aspx file

```
```xml
<div class="col-sm-6 table-responsive">
<asp:GridView ID="grdProducts" runat="server"
    AutoGenerateColumns="False" DataKeyNames="ProductID"
    ItemType="Ch18ProductMaintenance.Models.Product"
    OnCallingDataMethods="Control_CallingDataMethods"
    SelectMethod="GetProducts" SelectedIndex="0"
    AllowSorting="True" AllowPaging="True" PageSize="8"
    CssClass="table table-bordered table-striped table-condensed"
    OnPreRender="grdProducts_PreRender">
    <Columns>
        <asp:BoundField DataField="ProductID" HeaderText="ID"
            ReadOnly="True" SortExpression="ProductID">
            <ItemStyle CssClass="col-xs-2" />
        </asp:BoundField>
        <asp:BoundField DataField="Name" HeaderText="Name"
            SortExpression="Name">
            <ItemStyle CssClass="col-xs-6" />
        </asp:BoundField>
        <asp:BoundField DataField="CategoryID" HeaderText="Category">
            <ItemStyle CssClass="col-xs-3" />
        </asp:BoundField>
        <asp:CommandField ButtonType="Link" ShowSelectButton="true">
            <ItemStyle CssClass="col-xs-1" />
        </asp:CommandField>
    </Columns>
    <HeaderStyle CssClass="bg-halloween" />
    <PagerSettings Mode="NumericFirstLast" />
    <PagerStyle CssClass="pagerStyle"
        BackColor="#8c8c8c" HorizontalAlign="Center" />
    <SelectedRowStyle CssClass="warning" />
</asp:GridView>
</div>
```
```

```
```xml
<div class="col-sm-6">
<asp:ValidationSummary ID="ValidationSummary1" runat="server"
    ShowModelStateErrors="true" CssClass="text-danger" />
<asp:DetailsView ID="dvProduct" runat="server" DataKeyNames="ProductID"
    ItemType="Ch18ProductMaintenance.Models.Product"
    OnCallingDataMethods="Control_CallingDataMethods"
    SelectMethod="GetProduct" UpdateMethod="UpdateProduct"
    InsertMethod="Insert Product" DeleteMethod="DeleteProduct"
    AutoGenerateRows="False" OnItemDeleted="dvProduct_ItemDeleted"
    OnItemInserted="dvProduct_ItemInserted"
    OnItemUpdated="dvProduct_ItemUpdated"
    CssClass="table table-bordered table-condensed">
```
```