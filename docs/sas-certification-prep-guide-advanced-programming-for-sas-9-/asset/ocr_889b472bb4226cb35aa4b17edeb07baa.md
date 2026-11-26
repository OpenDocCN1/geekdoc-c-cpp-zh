# Objectives

In this chapter, you learn to

+   - create a table that has no rows by specifying columns and values
+   - create a table that has no rows by copying the columns and attributes from an existing table
+   - create a table that has rows, based on a query result
+   - display the structure of a table in the SAS log
+   - insert rows into a table by listing values
+   - insert rows into a table by specifying column-value pairs
+   - insert rows into a table, based on a query result
+   - create a table that has integrity constraints
+   - set the UNDO_POLICY option to control how PROC SQL handles errors in table insertions and updates
+   - display the integrity constraints of a table in the SAS log
+   - update values in existing rows of a table by using one expression and by using conditional processing with multiple expressions
+   - delete rows in a table
+   - add, modify, or drop (delete) columns in a table
+   - drop (delete) entire tables.

# Prerequisites

Before beginning this chapter, you should complete the following chapters:

+   - “Performing Queries Using PROC SQL” on page 4
+   - “Performing Advanced Queries Using PROC SQL” on page 29
+   - “Combining Tables Horizontally Using PROC SQL” on page 86.

# Understanding Methods of Creating Tables

You can use PROC SQL to create a table in three ways. The CREATE TABLE statement is used for all three methods, although the syntax of the statement varies for each method.