# Table 8.5 Important TableLayout and TableRow View Attributes

| Attribute Name (all begin with android:) | Applies to | Description | Value |
| :--- | :--- | :--- | :--- |
| collapseColumns | TableLayout | A comma-delimited list of column indices to collapse (zero based). | String or string resource; for example, "0,1,3,5". |
| shrinkColumns | TableLayout | A comma-delimited list of column indices to shrink (zero based). | String or string resource. Use ** for all columns; for example, "0,1,3,5". |
| stretchColumns | TableLayout | A comma-delimited list of column indices to stretch (zero based). | String or string resource. Use ** for all columns; for example, "0,1,3,5". |
| layout_column | TableRow child View | Index of the column this child View should be displayed in (zero based). | Integer or integer resource; for example, 1. |
| layout_span | TableRow child View | Number of columns this child View should span. | Integer or integer resource greater than or equal to 1; for example, 3. |

the screen width.The first TableRow has three columns; each cell has a Button object. The second TableRow puts only one Button control into the second column explicitly:

```
<TableLayout xmlns:android=
    "http://schemas.android.com/apk/res/android"
    android:id="@+id/TableLayout01*"
    android:layout_width="match_parent*"
    android:layout_height="match_parent*"
    android:gravity="center_vertical*"
    android:stretchColumns="**">
<TableRow
    android:id="@+id/TableRow01*"
    android:layout_width="match_parent*"
    android:layout_height="match_parent">
<Button
    android:id="@+id/ButtonLeft*"
```