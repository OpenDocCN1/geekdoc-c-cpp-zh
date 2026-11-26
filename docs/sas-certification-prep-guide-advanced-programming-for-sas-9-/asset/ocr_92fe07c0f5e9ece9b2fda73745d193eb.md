```
set sasuser.revenue;
run;
c. options msglevel=i;
data flights (index=(Frmto=(origin dest)));
set sasuser.revenue;
run;
d. options msglevel=n;
data flights (index=Promo);
set sasuser.revenue;
run;
```

Correct answer: c

To create an index at the same time that you create a data set, you use the INDEX= option in the DATA statement. You must assign a unique name to a composite index, while a simple index is automatically assigned the name of the key variable as its name. You can set the value of the MSGLEVEL= system option to I in order to see messages about indexes in the SAS log.

# 6. Which of the following is true?

+   a. When you add observations to a data set, the index(es) are automatically updated with additional value/identifier pairs.
+   b. When you rename a variable that is used as the key variable in a simple index, you must re-create the index.
+   c. When you delete a data set, the index file remains until you delete it as well.
+   d. When you copy a data set with the COPY statement, you must also copy the index file in another step.

Correct answer: a

For many maintenance tasks that you perform on a data set, SAS automatically performs corresponding tasks to the index file. For example, if you delete a data set, the index file is deleted as well. If you rename a data set with the CHANGE statement in the DATASETS procedure, SAS automatically renames the index file. If you copy a data set to a new location with the COPY statement in the DATASETS procedure, SAS automatically reconstructs the index file in the new location.

# 7. To create an index on an existing data set, you use

+   a. PROC DATASETS.
+   b. PROC SQL.
+   c. the DATA step with the INDEX= option, to rebuild the data set.
+   d. any of the above

Correct answer: d

You can use the DATASETS procedure or the SQL procedure to create an index on or delete an index from an existing data set. You can also rebuild the index with a DATA step and use the INDEX= option to create an index on the rebuilt data set. However, rebuilding a data set uses more system resources than adding an index to an existing data set with either the DATASETS or the SQL procedure.