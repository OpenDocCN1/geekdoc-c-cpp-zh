# TABLE 6.1 Continued

| Tag/Attribute | Function |
| :--- | :--- |
| style="height:height" | The height of the table on the page, either in exact pixel values or as a percentage of the page height. |
| style="background-color:color" | Background color of the table and individual table cells that don't already have a background color. |
| style="background-image: url(imageurl)" | A background image to display within the table and individual table cells that don't already have a background image. (If a background color is also specified, the color will show through transparent areas of the image.) |
| **Attributes** | |
| <tr>...</tr> | Defines a table row containing one or more cells (<td> tags). |
| **Attributes** | |
| style="text-align:alignment" | The horizontal alignment of the contents of the cells within this row. Possible values are left, right, and center. |
| style="vertical-align:alignment" | The vertical alignment of the contents of the cells within this row. Commonly used values include top, middle, and bottom. |
| style="background-color:color" | Background color of all cells in the row that do not already have a background color. |
| style="background-image: url(imageurl)" | Background image to display within all cells in the row that do not already have their own background image. |
| <td>...</td> | Defines a table data cell. |
| <th>...</th> | Defines a table heading cell. (Accepts all the same attributes and styles as <td>.) |
| **Attributes** | |
| style="text-align:alignment" | The horizontal alignment of the contents of the cell. Possible values are left, right, and center. |
| style="vertical-align:alignment" | The vertical alignment of the contents of the cell. Commonly used values are top, middle, and bottom. |
| rowspan="numrows" | The number of rows this cell will span. |
| colspan="numcols" | The number of columns this cell will span. |
| style="width:width" | The width of this column's cells, in exact pixel values or as a percentage of the table width. |