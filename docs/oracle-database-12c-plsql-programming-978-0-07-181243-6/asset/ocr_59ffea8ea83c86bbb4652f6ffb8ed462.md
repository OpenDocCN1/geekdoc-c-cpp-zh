Native Dynamic SQL (NDS), delivered in Oracle 9i Database and improved in Oracle Database 10g, 11g, and 12c, provides a replacement for all but two key features of the dbms_sql package. So, NDS is the future, but dbms_sql isn't quite the past. While you should consider moving appropriate dbms_sql code forward at the earliest opportunity, some dbms_sql code will remain relevant for awhile. NDS and the dbms_sql package let you create and execute SQL at runtime.

The chapter is divided into three principal areas:

+   - Dynamic SQL architecture
+   - Native Dynamic SQL (NDS)
+     - Dynamic statements
+     - Dynamic statements with inputs
+     - Dynamic statements with inputs and outputs
+     - Dynamic statements with an unknown number of inputs
+   - DBMS_SQL package
+     - Dynamic statements
+     - Dynamic statements with input variables
+     - Dynamic statements with variable inputs and fixed outputs
+     - Dynamic statements with variable inputs and outputs
+     - DBMS_SQL package

Dynamic SQL statements are a powerful technology that let you write and execute queries as your programs run. This means the DDL and DML statements can change as your programming needs change.

The architecture of dynamic statements applies to both NDS and dbms_sql. The architecture is covered first, and you should at least examine that section instead of going straight to the NDS section or dbms_sql section. NDS is covered before dbms_sql because you can do everything with NDS except two things:

+   - Manage dynamic statements when the number and data type of columns are unknown before runtime
+   - Convert LONG and RAW columns to variable length strings to either a VARCHAR2, CLOB, or NCLOB data types

You must use the dbms_sql package to manage those statements. The dbms_sql package is covered in detail, including the features replaced by NDS, because there's often a lot of old code that gets migrated and supported for years.