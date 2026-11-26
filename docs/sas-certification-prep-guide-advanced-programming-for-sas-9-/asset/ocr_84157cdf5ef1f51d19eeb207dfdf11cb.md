```
from airline.supervisors
embed libname airline 'c:\mysql';

c. proc sql;
    using airline 'c:\mysql';
    insert into sasuser.newview
    select * from airline.supervisors;

d. proc sql;
    create view sasuser.newview as
    select * from airline.supervisors
    using libname airline 'c:\mysql';
```

Correct answer: d

The USING clause enables you to embed a LIBNAME statement in your view definition. The USING clause must be the last clause in the CREATE VIEW statement.

+   7. PROC SQL views can access data from
+   a. a SAS data file.
+   b. another PROC SQL view.
+   c. a relational database table.
+   d. all of the above

Correct answer: d

PROC SQL views can access data from a SAS data file, a DATA step view, a PROC SQL view, or a relational database table.

+   8. When you are working with PROC SQL views, it is best to
+   a. avoid using an ORDER BY clause in a view.
+   b. avoid creating views that are based on tables whose structure might change.
+   c. specify a one-level name in the FROM clause if the view resides in the same SAS data library as the contributing table(s).
+   d. all of the above

Correct answer: d

When you are working with PROC SQL views, it is best to
* avoid using an ORDER BY clause in a view. If you specify an ORDER BY clause, the data must be sorted each time the view is referenced.
* avoid creating views that are based on tables whose structure might change. A view is no longer valid when it references a nonexistent column.
* specify a one-level name in the FROM clause if the view resides in the same SAS data library as the contributing table(s). Using a one-level name in the FROM clause prevents you from having to change the view if you assign a different libref to the SAS data library that contains the view and its contributing table or tables.

9. You can update the data underlying PROC SQL view using the INSERT, DELETE, and UPDATE statements under which of the following conditions: