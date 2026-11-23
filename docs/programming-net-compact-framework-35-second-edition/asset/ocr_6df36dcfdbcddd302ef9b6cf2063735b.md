```
dsetDB.Tables["Categories"].Select("CategoryName = 'Widgets'");
```

To save the reference to the first row in the array, you would code the following line. (Remember that arrays are zero-based; the first row of this array is row 0.)

```
drowx = dsetDB.Tables["Categories"].Select("CategoryName = 'Widgets'");[0];
```

Accessing columns by name makes your code more readable, but the code will execute more quickly if you access columns by index value rather than by name. A good performance strategy is to look up the row index value for the name once and thereafter access the column by index value.

We often think of a data table as a two-dimensional object, but we should think of it as a three-dimensional object. Each data element (i.e., each field) in a data table can have up to four values, referred to as versions: Current, Original, Proposed, and Default.

Having four possible values for each field does not necessarily make the data table four times as large, because values exist only when necessary. The Default version, for instance, applies at the column level, not the individual field level. There is at most one Default value per column, not one for each field.

In addition to multiple possible field versions, individual rows have a status value, such as Unchanged, Modified, Added, or Deleted. Understanding the meaning of the versions and status codes, and the relationship between them, is essential when programming for data sets.

To illustrate this, we focus on two field versions, Original and Current, and two row statuses, Unchanged and Modified.

When new rows are added to a data table, the Original and Current values are equal to each other and the status is set to Unchanged. When field values change in a data table—either because of changes done by your code or from user actions on a data-bound control—the new value becomes the Current value, the old value remains the Original value, and the state is set to Modified.

At some point in the execution of the program, you decide that you have “completed” your changes, that new values are no longer “new.” That is, you want the Original value thrown away and replaced with the Current value, and you want the row status set back to Unchanged. Normally, this desire to “shuffle” versions and statuses occurs because you have pushed the changes back to the underlying database, but it could occur for a variety of other reasons as well.