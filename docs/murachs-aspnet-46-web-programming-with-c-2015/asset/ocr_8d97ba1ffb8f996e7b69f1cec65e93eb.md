# The aspx file

Figure 14-9 shows the body of the aspx code for this application, which is stored in the Default.aspx file. Because you’ve already been introduced to all of the code in the aspx file, you should be able to follow it without much trouble. So I’ll just point out a few highlights.

First, the GridView control is formatted mostly by using Bootstrap CSS classes. You can see these classes in the CssClass property of this control. Note that because the table-striped class is included, it isn’t necessary to include RowStyle and AlternatingRowStyle elements.

The Columns element for the GridView control contains five BoundField child elements that define the fields displayed by the grid. All five columns are retrieved from the SQL data source. The first three of these BoundField elements include the SortExpression property to allow sorting. The fourth BoundField element includes the DataFormatString property to apply currency formatting. The ItemStyle elements for the first three BoundField elements set the widths of the fields, and the ItemStyle elements for the last two fields set the widths of the fields and right-align the fields. The last two BoundField elements also include a HeaderStyle element that right-aligns the headers for the fields.

A PagerSettings element is used to specify the types of pager controls to display. Then, a PagerStyle element assigns the pagerStyle class to the pager area, which applies some basic styles like a boldface font. It also sets the background color for the pager area and centers the pager buttons in the pager area.

Finally, the SqlDataSource control uses this Select statement to retrieve data from the Halloween database:

```
SELECT [ProductID], [Name], [CategoryID],
[UnitPrice], [OnHand] FROM [Products]
```

Because the DataSourceMode property isn’t set, the default of DataSet mode is used, which means that sorting and paging can be enabled.

# The code-behind file

The code-behind file for this application includes an event handler for the PreRender event of the GridView control, also shown in figure 14-9. This event handler contains a single statement that causes thead and tbody elements to be included in the table that’s rendered for the GridView. To refresh your memory on how this works, you can refer back to figure 14-4.