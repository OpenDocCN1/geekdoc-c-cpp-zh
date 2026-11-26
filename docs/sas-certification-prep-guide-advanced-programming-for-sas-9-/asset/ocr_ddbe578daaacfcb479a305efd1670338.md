b. LOAD
c. VALUES
d. CREATE TABLE

Correct answer: a

The INSERT statement is used to insert new rows into a new or existing table. There is no LOAD statement in PROC SQL. VALUES is a clause, and the CREATE TABLE statement is used to create a table.

8. Which of the following statements regarding the ALTER TABLE statement is false?

+   a. It allows you to update column attributes.
+   b. It allows you to add new columns in your table.
+   c. It allows you to drop columns in your table.
+   d. It allows you to change a character column to a numeric column.

Correct answer: d

The ALTER TABLE statement is used to modify attributes of existing columns (include the MODIFY clause), add new column definitions (include the ADD clause), or delete existing columns (include the DROP clause).

9. Which of the following displays the structure of a table in the SAS log?

+   a. proc sql;
+      describe *
+      from sasuser.payrollmaster;
+   b. proc sql;
+      describe contents sasuser.payrollmaster;
+   c. proc sql;
+      describe table sasuser.payrollmaster;
+   d. proc sql;
+      describe * from sasuser.payrollmaster;

Correct answer: c

The DESCRIBE TABLE statement lists the column attributes for a specified table.

10. Which of the following creates an empty table that contains the 2 columns FullName and Age?

+   a. proc sql;
+      create table work.names
+      (FullName char(25), Age num);
+   b. proc sql;
+      create table work.names as
+      (FullName char(25), Age num);
+   c. proc sql;
+      create work.names
+      (FullName char(25), Age num);