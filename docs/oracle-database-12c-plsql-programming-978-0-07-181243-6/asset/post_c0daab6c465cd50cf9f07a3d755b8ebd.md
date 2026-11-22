
The prototype for a cursor FOR loop statement is

```sql
FOR cursor_index IN [cursor_name[(parameter_list)] | (select_statement)] LOOP
repeating_statements
END LOOP;
```

The cursor index can be any identifier that you prefer. As when writing FOR loops in other languages, many developers use i as the cursor index (after all, i stands for iterator). Those same developers also tend to use j, k, l, and so forth as nested cursor index values, but you can use any non-identifier name you want as the cursor index.

Moreover, a cursor index for a cursor FOR loop is a pointer to a result set in a query work area. As described in Chapter 4, a query work area is a memory region (known as a context area) in the Oracle Database 12c Program Global Area (PGA). The query work area holds information on the query, including the rows returned by a query, the number of rows processed by the query, and a pointer to the parsed query. The query work area resides in the Oracle Shared Pool (see Appendix A).

## Static Implicit Cursor

This section shows you how to implement a static implicit cursor in a FOR loop. A static implicit cursor is composed of SQL keywords, table and column names, and numeric or string literal values. The alternative to a static implicit cursor in this case is a dynamic implicit cursor. The difference between a static implicit cursor and a dynamic implicit cursor is that a dynamic implicit cursor includes locally scoped variable names.

The following example (and many others in the chapter) depends on your having already run the seeding code, as discussed in the introduction. This particular cursor loop returns the names of Harry Potter films found in the video rental store sample database.

```sql
SQL> BEGIN
  2   FOR i IN (SELECT COUNT(*) AS on_hand,
  3              item_title AS title,
  4              item_rating AS rating
  5           FROM item
  6           WHERE item_title LIKE 'Harry Potter%'
  7           AND item_rating_agency = 'MPAA'
  8           GROUP BY item_title
  9           ORDER BY item_rating) LOOP
 10         dbms_output.put_line(
 11            i.on_hand||' | '||i.title||' rated '||i.rating);
 12         END LOOP;
 13     END;
 14   /
```

The cursor index points to the row, and the component selector (.) links the row pointer to the column name or alias assigned by the implicit cursor. This prints the following from inventory:

(3) Harry Potter and the Sorcerer's Stone [PG]
(3) Harry Potter and the Goblet of Fire [PG-13]
(3) Harry Potter and the Chamber of Secrets [PG]
(2) Harry Potter and the Prisoner of Azkaban [PG]
(1) Harry Potter and the Order of the Phoenix [PG-13]

There is no EXIT statement in the example because one isn't required. The EXIT statement is implicitly placed at the top of the loop right after the index counter. The index counter in a cursor loop checks for the presence of another row. The exit condition checks whether all rows have been read and exits when there are no more rows to read.

## Dynamic Implicit Cursor

As mentioned earlier, the difference between a dynamic implicit cursor and static implicit cursor is that the dynamic one embeds locally scoped variables. The variables act as placeholders and are substituted at runtime with the values from the local variables.

By making only slight changes, we can convert the implicit static cursor from the previous example into a dynamic implicit cursor. The following program adds a declaration block to declare a local variable and adds a placeholder variable to the SELECT statement:

```sql
SQL> DECLARE
  2   lv_item_title VARCHAR2(60) := 'Harry Potter';
  3  BEGIN
  4   FOR i IN (SELECT COUNT(*) AS on_hand
  5              , item_title AS title
  6              , item_rating AS rating
  7           FROM item
  8           WHERE item_title LIKE lv_item_title||'%'
  9            AND item_rating_agency = 'MPAA'
 10          GROUP BY item_title
 11             , item_rating
 12          ) LOOP
 13   dbms_output.put_line(
 14      i.on_hand||' | '||i.title||' rated '||i.rating);
 15   END LOOP;
 16  END;
 17  /
```

Line 2 adds a local lv_item_title variable and assigns a value of “Harry Potter” to it, and line 8 includes a reference to the local lv_item_title variable. The variable in the implicit cursor makes the cursor dynamic rather than static, notwithstanding that it acts like a constant in this program because the value is assigned in the declaration block. Naturally, it returns the same row set.

## Explicit Cursors

As discussed earlier in this section, you create an explicit cursor when you define it inside a declaration block. Explicit cursors can be static or dynamic SELECT statements. Static SELECT statements return the same query each time with potentially different results. The results change as the data changes in the tables or views. Dynamic SELECT statements act like parameterized subroutines. They run different queries each time, depending on the actual parameters provided when they're opened.

You open static and dynamic explicit cursors differently, provided they are defined with formal parameters. When they do not have formal parameters, you open them with the same syntax. The actual parameters are then mapped by local variable substitution.

Explicit cursors require you to open, fetch, and close them regardless of whether you're using simple loop statements, WHILE loop statements, or cursor FOR loop statements. You use the OPEN statement to open cursors, the FETCH statement to fetch records from cursors, and the CLOSE statement to close and release resources of cursors. These statements work with both dynamic and static cursors inside or outside of a looping structure. Cursor FOR loop statements implicitly open, fetch, and close cursors for you. The OPEN, FETCH, and CLOSE statements are key elements in both of the following subsections, “Static Explicit Cursors” and “Dynamic Explicit Cursors,” where the examples use simple loops.

The prototype for the OPEN statement is

```sql
OPEN cursor_name [(parameter [, parameter [, ...]])];
```

There are two prototypes for the FETCH statement. One assigns individual columns to variables, and the other assigns rows to record structure variables.

The prototype for assigning individual columns to matching variables is

```sql
FETCH cursor_name INTO variable [, variable [, ...]];
```

The prototype for assigning rows to record structure variables is

```sql
FETCH cursor_name INTO record_variable;
```

The prototype for the CLOSE statement is

```sql
CLOSE cursor_name;
```

## TABLE 5-7. Explicit Cursor Attributes

Table 5-7 lists the explicit cursor attributes, which work the same way for both dynamic and static explicit cursors. Although they have the same names as the implicit cursor attributes, listed in Table 5-5, they work differently. The explicit cursor attributes return different results based on where they are called in reference to the OPEN, FETCH, and CLOSE statements.

The %FOUND attribute signals that rows are available to retrieve from the cursor, and the %NOTFOUND attribute signals that all rows have been retrieved from the cursor. The %ISOPEN attribute lets you know that the cursor is already open, and thus it is something you should consider running before you attempt to open a cursor. As with implicit cursors, the %ROWCOUNT attribute tells you how many rows you've fetched at any given point. Only the %ISOPEN attribute works anytime without an error. The other three raise errors when the cursor isn't open. The Table 5-7 matrix captures these changing behaviors.

| Statement | State | %FOUND | %NOTFOUND | %ISOPEN | %ROWCOUNT |
| :--- | :--- | :--- | :--- | :--- | :--- |
| OPEN | Before | Exception | Exception | FALSE | Exception |
| | After | NULL | NULL | TRUE | 0 |
| First FETCH | Before | NULL | NULL | TRUE | 0 |
| | After | TRUE | FALSE | TRUE | 1 |
| Next FETCH | Before | TRUE | FALSE | TRUE | 1 |
| | After | TRUE | FALSE | TRUE | n + 1 |
| Last FETCH | Before | TRUE | FALSE | TRUE | n + 1 |
| | After | FALSE | TRUE | TRUE | n + 1 |
| CLOSE | Before | FALSE | TRUE | TRUE | n + 1 |
| | After | Exception | Exception | FALSE | Exception |

Static explicit cursors and dynamic explicit cursors are covered next in different subsections to organize the examples and highlight differences. The examples use simple loop statements, but you can also use explicit cursors in WHILE loop statements or nested inside range and cursor FOR loops.

## Static Explicit Cursors

A static explicit cursor is a SQL SELECT statement that doesn't change its behavior. An explicit cursor has four components. You define, open, fetch from, and close a cursor. The following example program defines, opens, fetches from, and closes a static cursor into a series of scalar variables:

```sql
SQL> DECLARE
  2  lv_id      item.item_id%TYPE;
  3  lv_title   VARCHAR2(60);
  4  CURSOR c IS
  5    SELECT   item_id
  6    ,        item_title
  7    FROM     item;
  8  BEGIN
  9    OPEN c;
 10    LOOP
 11      FETCH c
 12      INTO   lv_id
  13      ,      lv_title;
  14      EXIT WHEN c%NOTFOUND;
  15      dbms_output.put_line('Title ('||lv_title||')');
  16    END LOOP;
  17    CLOSE c;
  18  END;
  19  /
```

Line 2 declares a variable by using column anchoring, and line 3 declares a variable by using a static data type (that mirrors the physical column in the item table). You should really choose one or the other style, but I wanted you to see both in the same example. The program fetches two columns into two variables on lines 12 and 13. The assignment works because the data types of the local variables on lines 2 and 3 match those for the SELECT-list columns on lines 5 and 6 of the cursor definition. The program exits when there are no more records to fetch.

As covered in Chapter 3, cursors offer an alternative to anchoring individual variables to columns of a table, local record structures, and tables. That alternative lets you define a local lv_record variable and anchor it to the structure of the cursor, as shown in the next example:

```sql
SQL> DECLARE
  2  CURSOR c IS
  3  SELECT   item_id AS id
  4  ,        item_title AS title
  5  FROM     item;
  6  lv_record c%ROWTYPE;
  7  BEGIN
```
