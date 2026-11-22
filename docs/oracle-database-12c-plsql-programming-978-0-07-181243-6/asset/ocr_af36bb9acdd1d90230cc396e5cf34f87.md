As an example of table anchoring, you would declare an lv_dwarf variable of the dwarf table structure with a statement like this:

```
3 lv_dwarf_record dwarf%ROWTYPE;
```

The same syntax works to anchor the lv_dwarf_record variable to a dwarf table, a dwarf_cursor cursor, or dwarf_cursor system reference cursor variable. Alternatively, you can create a dwarf table associative array collection (covered in the next section) of the dwarf table's structure with the following syntax:

```
3 TYPE dwarf_table IS TABLE OF DWARF%ROWTYPE
4 INDEX BY PLS_INTEGER;
```

Where possible, you should use a %ROWTYPE anchor with a local cursor. I recommend that because changes to a cursor in the same block typically drives like changes to the program's other components. Anchoring to tables can present problems because a table's structure may evolve differently from the program relying on anchored structures. Table anchoring also creates context switches in your code, which you could find by tracing performance. You can check in the “SQL Tracing” section of Appendix A for instructions on tracing performance.

Oracle Database 12c introduces another factor when deciding whether or not to anchor to tables. The record structure of an anchored type contains only visible columns. That means you must anchor to explicit cursors when you want to access visible and invisible columns. Clearly, it’s a choice you need to make when designing the program.

# Visible and Invisible Column Anchoring

Oracle Database 12c supports both visible and invisible columns, but now when you use an asterisk (*) to select all columns, you get all visible columns only. You must write an explicit SELECT list to get both visible and invisible columns. Please read the “Invisible Columns” section in Appendix B if the concept is new to you.

A quick example shows this best. Let’s create a table (adopting J. R. R. Tolkien’s lingo):

```
SQL> CREATE TABLE dwarves
   ( dwarf_id NUMBER GENERATED AS IDENTITY
   , name VARCHAR2(20)
   , allegiance VARCHAR2(20) INVISIBLE );
```

Line 2 creates an identity column. An identity column automatically auto increments surrogate key values from an indirect sequence value. (Check the “Identity Columns” section in Appendix B for information about how you can best use identity columns.) Line 4 marks the allegiance column as invisible. Therefore, you won’t see the allegiance column when you describe the table or select columns with an asterisk (*).

As an example, a program that works with table anchoring when all columns are visible, like this

```
SQL> DECLARE
   /* Anchor to a table with an invisible column. */
   3 dwarf dwarves%ROWTYPE;
```