Then the controls can be positioned to the requested row by extracting the user-entered key value and specifying it when setting the default view's Filter property:

```
dtabProducts.DefaultView.RowFilter =
"ProductID = " + textGet.Text;
```

Because ProductID is the primary key, this limits the view to, at most, one row.

Using data views to assign the row to the text boxes in this situation does not lead to the data set updating problems that option had when used in conjunction with a scroll bar. When the user begins to enter a new key value after entering new field values in the old row, the focus does shift, the validation events are called, and the underlying data table is updated.

Conversely, assigning rows according to the current row, which is position-based rather than value-based, does not fit well with having users designate rows by search keys. No single property or method of the DataTable, DataView, or DataRow class translates a primary key value into a row number. If you need this type of translation, you need to write your own routine to provide it.

# 6.2.2.4 Assigning the Controls to a Row

Because, as we have just seen, this subject is so tightly tied to the issue of designating the row to be displayed, we have already covered it. We summarize with these points.

+   - If the user is designating the desired row by selecting from a multi-item control bound to the same data object as the single-item controls, do nothing.
+   - If the user is designating the desired row by entering an index value, bind your single-item controls to the data table, obtain the binding context for the data table from the form, and set the Position property to the index value.
+   - If the user is designating the desired row by entering a search value, bind your single-item controls to the data table's default view, and use the Filter property to accept only rows that contain the search value.