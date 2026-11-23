The page can now be opened in the browser to select room reservations, as shown in Figure 40-17.

# Sorting and Editing

Out of the box, the GridView supports sorting, paging, end editing, depending on the capabilities of the data source. For example, earlier in the chapter, Figure 40-14 shows the editing features of the EntityDataSource: automatic inserts, updates, and deletes. When this is selected, editing and deleting can be enabled with the GridView (see Figure 40-18).

![](bbox=[0.08, 0.3, 0.5, 0.45])

![](bbox=[0.58, 0.24, 0.82, 0.45])

# FIGURE 40-17

# FIGURE 40-18

Setting these options with the GridView sets the properties AllowPaging and AllowSorting, and adds a CommandField column with Delete, Edit, and Select buttons:

```
```
<asp:GridView ID="GridView1" runat="server" DataSourceID="EntityDataSource2"
    AllowPaging="True" AllowSorting="True"
    AutoGenerateColumns="False">
    <asp:CommandField ShowDeleteButtons="True" ShowEditButton="True"
        ShowSelectButton="True" />
    </Columns>
</asp:GridView>
```
```

The GridView just uses the name of the properties in the heading (Id, ReservedFrom, ReservedTo, Contact), and uses Label controls in read mode, and TextBox controls in edit mode, as shown in Figure 40-19. When the Edit button is clicked, the row changes to edit mode. In edit mode, TextBox controls are bound to the data. Changing the values there also changes the entities in the Entity Framework object context. Clicking Update invokes the SaveChanges method of the object context and writes the changes to the database.

| Edit | Delete | Select | Id | ReservedFrom | ReservedTo | Contact | RoomId |
|---|---|---|---|---|---|---|---|
| Update | Cancel | | 2 | 6/2/2013 3:00:00 PM | 6/2/2013 7:00:00 PM | Stephen | 2 |
| Edit | Delete | Select | 3 | 5/14/2013 9:00:00 AM | 5/14/2013 7:00:00 PM | Angela | 2 |

# FIGURE 40-19

# Customizing Columns

By default all the properties are shown. At least the heading should be changed, and the Id column should remain read-only in edit mode. Such customization is easy by opening the Fields editor, shown in Figure 40-20.