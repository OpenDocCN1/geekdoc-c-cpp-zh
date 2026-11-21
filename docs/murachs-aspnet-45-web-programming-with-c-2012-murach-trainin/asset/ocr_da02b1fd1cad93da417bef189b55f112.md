# A DetailsView control that allows paging

| Product ID: | bats01 |
| Name: | Flying Bats |
| Short Description: | Bats flying in front of moon |
| Long Description: | Bats flying in front of a full moon make for an awesome spectacle. |
| Category ID: | props |
| Image File: | cool1.jpg |
| Unit Price: | 69.9900 |
| On Hand: | 25 |
| << < > >> | |

# The .aspx code for the DetailsView control shown above

```
<asp:DetailsView ID="DetailsView1" runat="server" AutoGenerateRows="False"
DataKeyNames="ProductID" DataSourceID="SqlDataSource1"
Width="450px" AllowPaging="True">
<PagerSettings Mode="NextPreviousFirstLast" />
<Fields>
<asp:BoundField DataField="ProductID" HeaderText="ProductID"
ReadOnly="True"/>
<HeaderStyle Width="125px" />
<ItemStyle Width="325px" />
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

# Description

+   - The DetailsView control supports paging. Then, you can move from one item to the next by using the paging controls. This works much the same as it does for a GridView control, except that data from only one row is displayed at a time.
+   - For more information about paging, please refer to figure 14-6 in chapter 14.