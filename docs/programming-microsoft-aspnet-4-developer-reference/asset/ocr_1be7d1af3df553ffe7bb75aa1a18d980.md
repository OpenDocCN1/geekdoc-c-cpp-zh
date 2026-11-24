Each row predefined within a GridView control corresponds to a special type of grid item. The list of predefined types of items is nearly identical to that of the DataGrid, and it includes items such as the header, rows and alternating rows, the footer, and the pager. These items are static in the sense that they remain in place for the lifetime of the control in the application. Other types of items are active for a short period of time—the time needed to accomplish a certain operation. Dynamic items are the edit row, selected row, and EmptyData item. EmptyData identifies the body of the grid when the grid is bound to an empty data source.

> Note The GridView control provides a few properties specifically designed for accessibility. They are UseAccessibleHeader, Caption, CaptionAlign, and RowHeaderColumn. When you set RowHeaderColumn, all the column cells will be rendered with the default header style (boldface type). However, ShowHeader, HeaderStyle, and other header-related properties don't affect the column indicated by RowHeaderColumn.

Table 10-6 details the style properties available on the GridView control.

| Style | Description |
| --- | --- |
| AlternatingRowStyle | Defines the style properties for every other row in the table |
| EditRowStyle | Defines the style properties for the row being edited |
| FooterStyle | Defines the style properties for the grid's footer |
| HeaderStyle | Defines the style properties for the grid's header |
| EmptyDataRowStyle | Defines the style properties for the empty row, which is rendered when the GridView is bound to empty data sources |
| PagerStyle | Defines the style properties for the grid's pager |
| RowStyle | Defines the style properties for the rows in the table |
| SelectedRowStyle | Defines the style properties for the currently selected row |

Table 10-7 lists most of the properties that affect the appearance of the control, and Table 10-8 details the templating properties.

| Property | Description |
| --- | --- |
| BackImageUrl | Indicates the URL to an image to display in the background |
| Caption | The text to render in the control's caption |
| CaptionAlign | Alignment of the caption text |
| CellPadding | Indicates the amount of space (in pixels) between the contents of a cell and the border |
| CellSpacing | Indicates the amount of space (in pixels) between cells |
| EmptyDataText | Indicates the text to render in the control when it is bound to an empty data source |