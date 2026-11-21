
## How to enable sorting

The GridView control has a built-in ability to let the user sort the rows based on any or all of the columns displayed by the control. As figure 14-4 shows, all you have to do to enable sorting is set the AllowSorting attribute to True and provide a SortExpression attribute for each column you want to allow sorting for. When sorting is enabled for a column, the user can sort the data by clicking the column header. The first time it’s clicked, the data will be sorted in ascending sequence. The second time it’s clicked, the data will be sorted in descending sequence. And so on.

Note that a SortExpression attribute is automatically generated for each BoundField column that’s included by default or that you create with the Fields dialog box. As a result, instead of adding SortExpression attributes for the columns you want to allow sorting for, you must remove the SortExpression attributes for the columns you don’t want to allow sorting for. You can use the Fields dialog box to do that by clearing the SortExpression properties. Or, you can use the HTML Editor to delete the SortExpression attributes.

The code example in this figure allows sorting for three of the five fields displayed by the GridView control. For the first two fields, the SortExpression attribute simply duplicates the name of the data source column the field is bound to. If, for example, the user clicks the header of the ProductID column, the data is sorted on the ProductID field.

In some cases, though, you may want the sort expression to be based on two or more columns. To do that, you just use commas to separate the sort field names. In this example, the sort expression for the CategoryID column is “CategoryID, Name”. That way, any rows with the same category ID will be sorted by the Name column. Note that the first time the CategoryID column header is clicked, the rows will be sorted by the Name column in ascending sequence within the CategoryID column in ascending sequence. If the CategoryID column header is clicked again, the category IDs will remain in ascending sequence, but the names will be sorted in descending sequence.

It’s important to note that the GridView control doesn’t actually do the sorting. Instead, it relies on the underlying data source to sort the data. As a result, sorting will only work if the data source provides for sorting. For a SqlDataSource, this means that you need to use the default DataSet mode.

## A GridView control with sorting enabled

| ID | Name | Category | Unit Price | On Hand |
|---|---|---|---|---|
| pow01 | Austin Powers | costumes | $79.99 | 25 |
| frank01 | Frankenstein | costumes | $39.99 | 100 |
| hippie01 | Hippie | costumes | $79.99 | 40 |
| jar01 | Jar Jar | costumes | $59.99 | 25 |
| martian01 | Martian | costumes | $69.99 | 100 |
| super01 | Superman | costumes | $39.99 | 100 |
| bl01 | Black Light | fx | $19.99 | 200 |
| fog01 | Fog Juice (1qt) | fx | $9.99 | 500 |
| fog01 | Fog Machine | fx | $34.99 | 100 |
| at01 | Mini-strobe | fx | $13.99 | 200 |
| skullfog01 | Skull Fogger | fx | $39.95 | 50 |
| tim01 | T&L Machine | fx | $99.99 | 10 |

## The aspx code for the control shown above

```xml
<asp:GridView ID="GridView1" runat="server" AllowSorting="True"
    AutoGenerateColumns="False" DataKeyNames="ProductID"
    DataSourceID="SqlDataSource1">
    <Columns>
        <asp:BoundField DataField="ProductID" HeaderText="ID"
            ReadOnly="True" SortExpression="ProductID">
            <HeaderStyle HorizontalAlign="Left" />
            <ItemStyle Width="75px" />
        </asp:BoundField>
        <asp:BoundField DataField="Name" HeaderText="Name"
            SortExpression="Name">
            <HeaderStyle HorizontalAlign="Left" />
            <ItemStyle Width="200px" />
        </asp:BoundField>
        <asp:BoundField DataField="CategoryID" HeaderText="Category"
            SortExpression="CategoryID" />
        <asp:BoundField DataField="UnitPrice" DataFormatString="{0:c}"
            HeaderText="Unit Price">
            <HeaderStyle HorizontalAlign="Right" />
            <ItemStyle HorizontalAlign="Right" Width="85px" />
        </asp:BoundField>
        <asp:BoundField DataField="OnHand" HeaderText="On Hand">
            <HeaderStyle HorizontalAlign="Right" />
            <ItemStyle Width="85px" HorizontalAlign="Right" />
        </asp:BoundField>
    </Columns>
    <HeaderStyle BackColor="#B3EAEB" />
</asp:GridView>
```

## Description

- To enable sorting, set the AllowSorting attribute to True. Then, add a SortExpression attribute to each column you want to allow sorting for.
- For sorting to work, the DataSourceMode attribute of the data source must be set to DataSet mode.

## How to enable paging

Paging refers to the ability of the GridView control to display bound data one page at a time, along with paging controls that let the user select which page of data to display next. As figure 14-5 shows, the GridView control lets you enable paging simply by setting the AllowPaging attribute to True.

When you enable paging, an additional row is displayed at the bottom of the GridView control to display the paging controls. If you want, you can provide a PagerStyle element to control how this row is formatted. In the example in this figure, the PagerStyle element specifies a background color for the pager row and centers the pager controls horizontally.

Unlike sorting, the GridView control doesn't delegate the paging function to the underlying data source. Like sorting, however, paging works only for data sources that are in DataSet mode.

## A GridView control with paging enabled

| ID | Name | Category | Unit Price | On Hand |
|---|---|---|---|---|
| arm001 | Freddie Arm | props | $20.95 | 200 |
| bats01 | Flying Bats | props | $69.99 | 25 |
| b01 | Black Light | fx | $19.99 | 200 |
| cat01 | Deranged Cat | props | $19.99 | 45 |
| Fog01 | Fog Machine | fx | $34.99 | 100 |
| Fog01 | Fog Juice (1qt) | fx | $9.99 | 500 |
| Frank01 | Frankenstein | costumes | $39.99 | 100 |
| Fred01 | Freddie | masks | $29.99 | 50 |
| head01 | Michael Head | props | $29.99 | 100 |
| head02 | Saw Head | props | $29.99 | 100 |

## The aspx code for the control shown above

```xml
<asp:GridView ID="GridView1" runat="server" AllowPaging="True"
AutoGenerateColumns="False" DataKeyNames="ProductID"
DataSourceID="SqlDataSource1">
<Columns>
<asp:BoundField DataField="ProductID" HeaderText="ID"
ReadOnly="True">
<HeaderStyle HorizontalAlign="Left" />
<ItemStyle Width="75px" />
</asp:BoundField>
<asp:BoundField DataField="Name" HeaderText="Name">
<HeaderStyle HorizontalAlign="Left" />
<ItemStyle Width="200px" />
</asp:BoundField>
<asp:BoundField DataField="CategoryID" HeaderText="Category" />
<asp:BoundField DataField="UnitPrice" DataFormatString="{0:c}"
HeaderText="Unit Price">
<HeaderStyle HorizontalAlign="Right" />
<ItemStyle Width="85px" HorizontalAlign="Right" />
</asp:BoundField>
<asp:BoundField DataField="OnHand" HeaderText="On Hand">
<HeaderStyle HorizontalAlign="Right" />
<ItemStyle Width="85px" HorizontalAlign="Right" />
</asp:BoundField>
</Columns>
<PagerStyle BackColor="#B3EAEB" />
<PagerStyle BackColor="#B3EAEB" HorizontalAlign="Center" />
</asp:GridView>
```

## Description

- To enable paging, set the AllowPaging attribute to True. Then, add a PagerStyle element to define the appearance of the pager controls. You can also add a PagerSettings element as described in the next figure to customize the way paging works.
- For paging to work, the DataSourceMode attribute of the data source must be set to DataSet mode.

## How to customize paging

Figure 14-6 shows how you can customize the way paging works with a GridView control. To start, the two attributes in the first table let you enable paging and specify the number of data rows that will be displayed on each page. The default setting for the second attribute is 10.

You can also customize the appearance of the pager area by including a PagerSettings element between the start and end tags of a GridView control. Then, you can use the attributes in the second table for the customization. The most important of these attributes is Mode, which determines what buttons are displayed in the pager area. If, for example, you set the mode to NextPrevious, only Next and Previous buttons will be displayed.

If you specify Numeric or NumericFirstLast for the Mode attribute, individual page numbers are displayed in the pager area so the user can go directly to any of the listed pages. You can then use the PageButtonCount attribute to specify how many of these page numbers should be displayed in the pager area. Note that if you specify NumericFirstLast, the first and last buttons are displayed only if the total number of pages exceeds the value you specify for the PageButtonCount attribute and the first or last page isn't displayed.

The remaining attributes in this table let you control the text or image that's displayed for the various buttons. By default, the values for the First, Previous, Next, and Last buttons use less-than and greater-than signs, but the example shows how you can change the text for these buttons.

When you use paging, you should know that, by default, all of the rows from the data source are retrieved each time a different page is displayed. If the data source contains a large number of rows, this can be inefficient. Because of that, ASP.NET 4.5 adds two properties to the GridView control that you can use to read just the rows you need for each page.

The first property, AllowCustomPaging, lets you enable custom paging. Then, when the user clicks a pager control to display another page of data, the application can respond to the PageIndexChanging event. Among other things, the event handler for this event must set the second new property, VirtualItemCount, to the total number of rows in the data source. For more information on how to code this event handler, please see online help.
