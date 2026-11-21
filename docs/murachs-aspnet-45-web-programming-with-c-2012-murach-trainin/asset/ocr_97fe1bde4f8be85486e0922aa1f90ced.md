# A DetailsView control that displays data for a selected product

![](bbox=[0.15, 0.11, 0.54, 0.29])

# The aspx code for the DetailsView control shown above

```
<asp:DetailsView ID="DetailsView1" runat="server" AutoGenerateRows="False"
    DataKeyNames="ProductID" DataSourceID="SqlDataSource2" Width="450px">
    <Fields>
        <asp:BoundField DataField="ProductID" HeaderText="Product ID:"
            ReadOnly="True">
            <HeaderStyle Width="125px" />
            <ItemStyle Width="325px" />
        </asp:BoundField>
        <asp:BoundField DataField="Name" HeaderText="Name:" />
        <asp:BoundField DataField="ShortDescription" HeaderText="Short Description:" />
        <asp:BoundField DataField="LongDescription" HeaderText="Long Description:" />
        <asp:BoundField DataField="CategoryID" HeaderText="Category ID:" />
        <asp:BoundField DataField="ImageFile" HeaderText="Image File:" />
        <asp:BoundField DataField="UnitPrice" HeaderText="Unit Price:" />
        <asp:BoundField DataField="OnHand" HeaderText="On Hand:" />
    </Fields>
</asp:DetailsView>
```

# Three modes of the DetailsView control

| Mode | Description |
|---|---|
| ReadOnly | Used to display an item from the data source. |
| Edit | Used to edit an item in the data source. |
| Insert | Used to insert a new item into the data source. |

# Description

+   - The DetailsView control displays data for a single row of a data source. It is typically used in combination with a drop-down list or GridView control that is used to select the item to be displayed.
+   - The DetailsView element includes a Fields element that contains a BoundField element for each field retrieved from the data source.
+   - You can edit the fields collection by choosing Edit Fields from the smart tag menu of a DetailsView control.