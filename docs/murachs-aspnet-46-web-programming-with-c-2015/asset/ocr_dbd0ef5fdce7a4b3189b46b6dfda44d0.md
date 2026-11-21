# A GridView control with paging enabled

| ID | Name | Category | Unit Price | On Hand |
|---|---|---|---|---|
| arm01 | Freddie Arm | props | $20.95 | 200 |
| bats01 | Flying Bats | props | $69.99 | 25 |
| bl01 | Black Light | fx | $19.99 | 200 |
| cat01 | Deranged Cat | props | $19.99 | 45 |
| fog01 | Fog Machine | fx | $34.99 | 100 |
| fogj01 | Fog Juice (1qt) | fx | $9.99 | 500 |
| frank01 | Frankenstein | costumes | $39.99 | 100 |
| fred01 | Freddie | masks | $29.99 | 50 |
| head01 | Michael Head | props | $29.99 | 100 |
| head02 | Saw Head | props | $29.99 | 100 |
| | | | 1 2 3 | |

# The aspx code for the control shown above

```
<asp:GridView ID="GridView1" runat="server" AllowPaging="true"
AutoGenerateColumns="False" DataKeyNames="CategoryID"
DataSourceID="SqlDataSource1" UseAccessibleHeader="true"
CssClass="table table-bordered table-striped table-condensed"
OnPreRender="GridView1_PreRender">
<Columns>
<asp:BoundField DataField="ProductID" HeaderText="ID"
ReadOnly="True">
<ItemStyle CssClass="col-xs-1" /></asp:BoundField>
<asp:BoundField DataField="Name" HeaderText="Name">
<ItemStyle CssClass="col-xs-4" /></asp:BoundField>
<asp:BoundField DataField="CategoryID" HeaderText="Category">
<ItemStyle CssClass="col-xs-2" /></asp:BoundField>
<asp:BoundField DataField="UnitPrice" HeaderText="Unit Price"
DataFormatString="{0:c}">
<ItemStyle CssClass="col-xs-2 text-right" />
<HeaderStyle CssClass="text-right" />
</asp:BoundField>
<asp:BoundField DataField="OnHand" HeaderText="On Hand">
<ItemStyle CssClass="col-xs-2 text-right" />
<HeaderStyle CssClass="text-right" />
</asp:BoundField>
</Columns>
<PagerStyle CssClass="pagerStyle" HorizontalAlign="Center" />
</asp:GridView>
```

# Description

+   • To enable paging, set the AllowPaging property to True. Then, add a PagerStyle element to define the appearance of the pager controls. You can also add a PagerSettings element as described in the next figure to customize the way paging works.
+   • For paging to work, the DataSourceMode property of the data source must be set to DataSet mode, which it is by default.