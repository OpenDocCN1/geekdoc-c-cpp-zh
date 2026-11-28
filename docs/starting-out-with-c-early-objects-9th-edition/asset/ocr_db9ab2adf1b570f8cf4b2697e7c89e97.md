HTML tables are quite simple. They consist of rows of cells where each cell holds a unit of information referred to as table data. The information comprising the table is marked with HTML tags as shown in Table 11-4.

# Table 11-4 HTML Tags for Formatting Tables

| Tag | Description |
| --- | --- |
| `<table>` | Marks the beginning of the table |
| `</table>` | Marks the end of the table |
| `<tr>` | Marks the beginning of a row in the table |
| `</tr>` | Marks the end of a row in the table |
| `<td>` | Marks the beginning of data in a single cell of the table |
| `</td>` | Marks the end of data in a single cell of the table |
| `<th>` | Marks the beginning of the header for a single column of the table |
| `</th>` | Marks the end of the header for a single column of the table |

The `<table>` tag normally causes a browser to display tables with no borders. To display tables with borders, the `border` attribute can be used. For example, the data table shown in Table 11-5 can be displayed using the following HTML markup, identified here as the contents of a file named table.html. The file can be found on the book's companion website.

# Table 11-5 Sample Input Data for the HTML Table Program

| Name | Address | Phone |
| --- | --- | --- |
| Mike Sane | 1215 Mills St | 630-555-1293 |
| Natasha Upenski | 513 Briarcliff Ln | 412-555-1004 |

```
Contents of table.html

<table border = "1">
<tr>
<th> Name </th>
<th> Address </th>
<th> Phone </th>
</tr>
<tr>
<td> Mike Sane </td>
<td> 1215 Mills St </td>
<td> 630-728-1293 </td>
</tr>
<tr>
<td> Natasha Upenski </td>
<td> 513 Briarcliff Ln </td>
<td> 412-672-1004 </td>
</tr>
</table>
```