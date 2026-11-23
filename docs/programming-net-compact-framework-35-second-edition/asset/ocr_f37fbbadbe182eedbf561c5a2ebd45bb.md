# TABLE 4.12: Obtaining DataGrid and Bound DataTable Information (Continued)

| Reference Number | Datum | Path (Where e is the MouseEventArgs Parameter) |
| :--- | :--- | :--- |
| 9 | TableName of bound data object | DataGrid.DataSource.TableName |
| 10 | TableStyle used with bound data object | TableStyle object whose MappingName property value equals #9 |
| 11 | Data object row number of DataGrid row number X | X |
| 12 | Data object column name of DataGrid column number Y | MappingName property value of GridColumnStyles[Y] of #10 |
| 13 | Data object column number of DataGrid column number Y | Column number of #12 |
| 14 | Data object data element that maps to DataGrid row X, column Y | Value of DataTable.Rows[X] of #11 |
| 15 | Data type of data object data element that maps to DataGrid row X, column Y | GetType method of #14 |

To illustrate Table 4.12, we will write a sample application. This application is located in the DisplayBindingInfo project.

The application will react to CurrentCellChanged events and MouseMove events by displaying information about the current cell and the cell located beneath the mouse. This information includes the cell type, row number, and column number of the cell; the contents of the cell; the column name, value, and data type of the bound field in the underlying DataTable; and the primary key value of the current row. This information is necessary not only to determine the cell in question but also to access the corresponding data element within the bound DataTable.

Normally, we do not respond to MouseMove events in our sample applications because most applications must run in a nonmouse environment. In this application, however, we use the MouseMove event rather than the MouseDown or MouseUp event because the information displayed is applicable