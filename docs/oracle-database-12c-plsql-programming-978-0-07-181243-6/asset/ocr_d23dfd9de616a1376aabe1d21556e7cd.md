You use IN mode parameters when executing a SQL statement. The IN OUT or OUT mode requires that you enclose the SQL statement inside an anonymous block, or that you call a PL/SQL function or procedure. The Oracle documentation from Oracle Database 11g forward makes the following recommendations regarding placeholder variables:

+   If a dynamic SQL SELECT statement returns at most one row, you should return the value through an INTO clause. This requires that you either open the statement as a reference cursor or enclose the SQL statement inside an anonymous block. The former does not use an IN OUT or OUT mode parameter in the USING clause, while the latter requires it.

+   If a dynamic SQL SELECT statement returns more than one row, you should return the value through a BULK COLLECT INTO clause. Like the INTO clause, the bulk collection requires that you either (a) open the statement as a reference cursor, or (b) enclose the SQL statement inside an anonymous block. The former does not use an IN OUT or OUT mode parameter in the USING clause, while the latter requires it.

+   If a dynamic SQL statement is a DML statement with input only placeholders, you should put them in the USING clause.

+   If a dynamic SQL statement is a DML statement and uses a RETURNING INTO clause, you should put the input values in the USING clause and put the output values in the NDS RETURNING INTO clause.

+   If the dynamic SQL statement is a PL/SQL anonymous block or CALL statement, then you should put both input and output parameters in the USING clause. All parameters listed in the USING clause are IN-only mode parameters. You must override the default and designate them as IN OUT or OUT.

The examples in this section demonstrate all approaches with SQL statements and calling a PL/SQL anonymous block. As a rule of thumb, you should avoid enclosing an NDS statement in an anonymous block because using the RETURNING INTO clause is superior and simpler.

The following example rewrites the insert_item procedure from the prior section. This one uses bind variables:

![](bbox=[0.05, 0.63, 0.08, 0.65])

```
SQL> CREATE OR REPLACE PROCEDURE insert_item
 2  ( pv_asin        VARCHAR2
 3  , pv_item_type   VARCHAR2
 4  , pv_item_title  VARCHAR2
 5  , pv_item_subtitle VARCHAR2 := ''
 6  , pv_rating      VARCHAR2
 7  , pv_agency      VARCHAR2
 8  , pv_release_date DATE ) IS
 9  stmt   VARCHAR2(2000);
10
11  BEGIN
12   stmt := 'INSERT INTO item VALUES '
13         || '( :item1_nextval '
14         || ', :'||'ASIN'||CHR(58)||'asin' ,
15         || ', (SELECT common_lookup_id
16         || ' WHERE common_lookup_type = :item_type)'
```