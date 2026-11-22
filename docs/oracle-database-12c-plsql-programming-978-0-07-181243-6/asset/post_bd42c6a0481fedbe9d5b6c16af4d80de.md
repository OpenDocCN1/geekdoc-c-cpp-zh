
```sql
9 BEGIN
10 SELECT item_title
11 , item_subtitle
12 BULK COLLECT INTO lv_fulltitle
13 FROM item;
14 -- Print one element of a structure.
15 FOR i IN 1..lv_fulltitle.COUNT LOOP
16 dbms_output.put_line('Title ['||lv_fulltitle(i).title||']');
17 END LOOP;
18 END;
19 /
```

Lines 3 through 5 define a record structure of two elements. Line 6 defines title_table as a collection of the title_record record structure. Line 8 declares a variable of the title_table collection. Then, the SELECT statement assigns the values of two columns through a bulk collection into the lv_fulltitle collection on line 12.

## LIMIT-Constrained Collection Targets

The LIMIT statement lets you set the maximum number of rows returned by a bulk collection. It constrains the bulk collection. You can only constrain the number of rows returned by explicit cursors in a FETCH statement.

The downside to this approach is tied to how interactive applications work. Interactive applications generally require all or nothing, not just some of the records. Batch processing programs that manage large transaction processing steps are the best candidates for leveraging this approach. So, the LIMIT statement is useful when you're doing best candidate processing or pulling very large cursors, but not when you're dealing with interactive programs.

Just take note of these words of advice about setting the LIMIT value: If your LIMIT value is too large, your Oracle RDBMS will spend an inordinate amount of time managing the cursor in memory and too little time doing the work. Make sure the LIMIT value is intelligently sized. I find that setting the LIMIT value to a number between 500 and 1,000 rows is ample. Anything below 500 isn't worth your time to write the additional code.

The next two subsections demonstrate how to use the LIMIT statement with both the parallel collection and record collection approaches.

### Parallel Collection Targets

As discussed earlier, parallel collections are typically synchronized scalar collection variables. Parallel collections may differ by scalar data type but each must have the same number of rows and matching index values. The prior examples use bulk collection with implicit cursors, but you can also use explicit cursors.

The following program demonstrates how to manage a bulk collection ten rows at a time with an explicit cursor:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_240_0.png)

```sql
SQL> DECLARE
... same as previous parallel collection example ...
7 -- Declare an explicit cursor.
8 CURSOR c IS
9 SELECT item_title AS title
10 , item_subtitle AS subtitle
11 FROM item;
12 BEGIN
13   OPEN c;
14   LOOP
15     -- Fetch explicit cursor into a record collection.
16     FETCH c
17     BULK COLLECT INTO lv_title
18       , lv_subtitle LIMIT 10;
19     EXIT WHEN lv_title.COUNT = 0;
20       ... same as previous printing for loop ...
21
22     END LOOP;
23
24   END;
25   /
```

Lines 8 through 11 add the definition of an explicit cursor. The cursor is opened and fetched by using a bulk collection operation on lines 16 through 18. The fetch retrieves only ten rows at a time because of the appended LIMIT clause. The LIMIT clause means all iterations through the loop fetch all available rows up to ten rows of data from the open cursor. The last iteration through the loop shouldn't fetch any rows. Please note that line 19 introduces a new type of exit guard. The exit condition in this case checks whether the collection is empty before it exits the loop. More or less, this approach is equivalent exit logic for an ordinary cursor.

```sql
EXIT WHEN c%NOTFOUND;
```

While ten is a small number, the idea is to limit consumed memory and minimize the number of parses, executes, and fetches. A better number is 250 or 500 because that typically doesn't bottleneck processing or strain computational resources for the database.

### Record Collection Targets

Over time, if not immediately obvious, you should find that record collection variables are typically better solutions than parallel scalar collections. The next program shows you how to manage bulk collections with an explicit cursor and record collection variable. It limits processing to no more than ten rows with each pass through the loop.

The example program places a LIMIT on how many rows can be processed by the bulk collection.

The code follows:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_241_0.png)

```sql
SQL> DECLARE
  9   -- . same as previous bulk record collection example ...
 10   -- Declare an explicit cursor.
 11   CURSOR c IS
 12   SELECT
 13     item_title AS title
 14   ,      item_subtitle AS subtitle
 15   FROM   item;
 16
 17   BEGIN
 18     OPEN c;
 19     LOOP
 20       -- Fetch explicit cursor into a record collection.
 21       FETCH c
 22       BULK COLLECT INTO lv_fulltitle LIMIT 10;
 23       EXIT WHEN lv_fulltitle.COUNT = 0;
 24         ... same as previous printing for loop ...
 25
 26       END LOOP;
 27
 28     END;
 29   /
```

Lines 10 through 13 hold the explicit cursor, and the bulk collect into a record collection occurs on line 19. The LIMIT clause ensures ten or fewer rows are processed each time the code traverses the result set from the cursor. Line 20 checks to see when there aren't any more rows to process. That's the only time the lv_fulltitle collection should contain zero elements.

## FORALL Statements

The FORALL loop is designed to work with Oracle collections. It lets you insert, update, and delete bulk data. This section focuses on how to use the FORALL statement and build on the introduction of collections in Chapter 3. Chapter 6 covers collections in greater depth.

These examples build on the bulk collection examples from the previous section. They also depend on an item_temp table, which serves as the table for INSERT, UPDATE, and DELETE statements. You should create the table by using the following syntax:

```sql
SQL> CREATE TABLE item_temp
  2  ( item_id        NUMBER
  3  , item_title     VARCHAR2(62)
  4  , item_subtitle  VARCHAR2(60) );
```

The following subsections are ordered to support the example code. You insert, update, and delete the data using FORALL statements. Then, you can drop the item_temp table from the database.

### INSERT Statement

Bulk inserts require that you use scalar collections inside the VALUES clause. That means you can use parallel collections of scalar variables, or you can use dot notation to supply field elements of a record collection. Any attempt to simply insert the record into the table raises an ORA-00947 “not enough values” error.

The following example code uses scalar collections to perform a bulk insert:

```sql
SQL> DECLARE
  2  -- Define a record type.
  3  TYPE item_record IS RECORD
  4  ( id        NUMBER
  5  , title     VARCHAR2(62)
  6  , subtitle  VARCHAR2(60));
  7  -- Define a collection based on the record data type.
  8  TYPE item_table IS TABLE OF item_record;
  9  -- Declare a variable of the collection data type.
 10  lv_fulltitle ITEM_TABLE;
 11  -- Declare an explicit cursor.
 12  CURSOR c IS
 13  SELECT item_id AS id
 14  , item_title AS title
 15  , item_subtitle AS subtitle
 16  FROM item;
 17  BEGIN
 18  OPEN c;
 19  LOOP
 20  FETCH c
 21      BULK COLLECT INTO lv_fulltitle LIMIT 10;
 22      EXIT WHEN lv_fulltitle.COUNT = 0;
 23      FORALL i IN lv_fulltitle.FIRST..lv_fulltitle.LAST
 24          INSERT INTO item_temp
 25          VALUES
 26          (lv_fulltitle(i).id
 27          , lv_fulltitle(i).title
 28          , lv_fulltitle(i).subtitle );
 29          /* Print the number of rows inserted per iteration. */
 30          dbms_output.put_line('['||SQL%ROWCOUNT||'] Inserted.');
 31      END LOOP;
 32      END;
 33      /
```

The FORALL statement on line 23 reads the lv_fulltitle collection but its size is constrained by the BULK COLLECT statement's LIMIT clause. That means the FORALL statement processes only ten or fewer rows when performing the INSERT statement. The record type holds an index value to the collection and a component selector (.) to the field element in the record type. Line 30 shows you how to use the %ROWCOUNT bulk collection attribute on the implicit INSERT statement to the item_temp table. If you've forgotten, the SQL%ROWCOUNT applies to your last processed DML statement.

The real performance advantage comes by placing the COMMIT statement after the end of the loop. Otherwise, you commit for each batch of inserts. There are occasions when the size of data inserted makes it more advantageous to put the COMMIT statement as the last statement in the loop. You should examine the size factors and discuss them with your DBA when you analyze statement performance.

If the value of a LIMIT statement is small, such as 10, I recommend that you never commit inside a loop in production. On the other hand, if the value is between 500 and 1,000, I recommend that you commit inside the loop. If you don't write code to commit inside the loop with that type of record set, you will certainly produce code that adversely impacts the database because it forces the database to manage unnecessary redo actions.

### UPDATE Statement

Bulk updates require that you use parallel scalar collections or field element references to record collections. As you saw in the previous section, you also must use parallel scalar collections or field element references to a record collection inside the VALUES clause of an INSERT statement.

The following example code uses scalar collections to perform a bulk UPDATE statement:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_243_0.png)

```sql
SQL> DECLARE
  ... same as previous bulk insert example ...
  23      -- Bulk update statement in a FORALL loop.
  24      FORALL i IN lv_fulltitle.FIRST..lv_fulltitle.LAST
  25          UPDATE item_temp
  26          SET    item_id = lv_fulltitle(i).id
  27          ,    item_title = lv_fulltitle(i).title
  28          ,    item_subtitle = lv_fulltitle(i).subtitle
  29          WHERE  item_id = lv_fulltitle(i).id
  30          AND  NOT (item_title = lv_fulltitle(i).title AND
  31          item_subtitle = lv_fulltitle(i).subtitle);
```
