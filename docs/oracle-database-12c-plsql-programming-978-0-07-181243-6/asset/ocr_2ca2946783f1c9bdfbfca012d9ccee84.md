Like the varray and table collection examples presented earlier, the primary definition is on line 2. After creating these types, you can query them with the following (albeit complex) syntax:

```
SQL> COLUMN EXEMPLAR FORMAT A40
SQL> SELECT *
  2  FROM TABLE(
  3      SELECT CAST(COLLECT(
  4          people_object(
  5              'Men',
  6              prominent_object('Aragorn','3rd Age')
  7          )
  8      ) AS people_table
  9  )
 10  FROM dual);
```

The query shows that you need to call the COLLECT function to put the composite object into a runtime collection. Then, you can CAST the runtime collection to a known schema-level collection data type. Finally, you can SELECT the data by using the TABLE function to convert it into an aggregate result set (fancy speak for any result set from a SELECT statement). It prints the following:

```
RACE       EXEMPLAR(NAME, AGE)
-------- ----------------------------------------
Men      PROMINENT_OBJECT('Aragorn', '3rd Age')
```

The only problem with this output is the constructor versus column values for the nested pseudo (at this point) collection. You can fix that by unnesting the query with a CROSS JOIN, like

```
SQL> SELECT o.race, n.name, n.age
   ...
 10  FROM dual) o CROSS JOIN
 11  TABLE(
 12      SELECT CAST(COLLECT(exemplar) AS prominent_table)
 13  FROM dual) n;
```

Line 1 (or the SQL line) shows the SELECT list's three columns. If you were to include an asterisk, the query would return four columns. In addition to the three columns from the SELECT list, it would return the exemplar column, because the cross join simply adds the new columns to the same row of data. The o.alias represents the outer query, and the n alias represents the nested table, which is based on a prominent_object object type. This represents the nested columns matched against the single row where they're linked. A cross join (or Cartesian product) returns the number of rows found in the nested table because it's always matched against the containing row. It prints

```
RACE       NAME         AGE
-------- ---------- ----------
Men      Argonn       3rd Age
```

The TABLE function returns an aggregate result set that is compatible with the rest of the query. The SELECT statement and the CAST and COLLECT functions let us work with a single element rather than a real table collection. The exemplar column is returned by the query but