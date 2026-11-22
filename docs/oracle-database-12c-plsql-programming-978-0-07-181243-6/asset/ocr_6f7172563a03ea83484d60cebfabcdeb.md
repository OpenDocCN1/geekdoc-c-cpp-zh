The prototype for a cursor FOR loop statement is

```
FOR cursor_index IN [cursor_name[(parameter_list)] | (select_statement)] LOOP
repeating_statements
END LOOP;
```

The cursor index can be any identifier that you prefer. As when writing FOR loops in other languages, many developers use i as the cursor index (after all, i stands for iterator). Those same developers also tend to use j, k, 1, and so forth as nested cursor index values, but you can use any non-identifier name you want as the cursor index.

Moreover, a cursor index for a cursor FOR loop is a pointer to a result set in a query work area. As described in Chapter 4, a query work area is a memory region (known as a context area) in the Oracle Database 12c Program Global Area (PGA). The query work area holds information on the query, including the rows returned by a query, the number of rows processed by the query, and a pointer to the parsed query. The query work area resides in the Oracle Shared Pool (see Appendix A).

# Static Implicit Cursor

This section shows you how to implement a static implicit cursor in a FOR loop. A static implicit cursor is composed of SQL keywords, table and column names, and numeric or string literal values. The alternative to a static implicit cursor in this case is a dynamic implicit cursor. The difference between a static implicit cursor and a dynamic implicit cursor is that a dynamic implicit cursor includes locally scoped variable names.

The following example (and many others in the chapter) depends on your having already run the seeding code, as discussed in the introduction. This particular cursor loop returns the names of Harry Potter films found in the video rental store sample database.

```
SQL> BEGIN
  2   FOR i IN (SELECT COUNT(*) AS on_hand
  3              item_title AS title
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