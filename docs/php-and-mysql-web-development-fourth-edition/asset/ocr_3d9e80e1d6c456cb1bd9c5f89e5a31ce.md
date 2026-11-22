+   char *org_table
+   
+   This member is similar to table, except that table aliases are ignored. That is, org_table represents the original table name. For a column selected from a view, table is the underlying table name. For a column that is calculated as the result of an expression, org_table is an empty string.

+   char *db
+   
+   The database in which the table containing the column is located, as a null-terminated string. For a column that is calculated as the result of an expression, db is an empty string.

+   char *catalog
+   
+   The catalog name. Currently, this value is always "def".

+   char *def
+   
+   The default value for the column, as a null-terminated string. This member of the MYSQL_FIELD structure is set only for result sets obtained by calling mysql_list_fields() (a deprecated function), and is NULL otherwise. Default values for table columns also can be obtained by executing a DESCRIBE tbl_name or SHOW COLUMNS FROM tbl_name statement and examining the result set.

+   unsigned long length
+   
+   The length of the column, as specified in the CREATE TABLE statement used to create the table. For a column that is calculated as the result of an expression, the length is determined from the elements in the expression.

+   unsigned long max_length
+   
+   The length of the longest column value actually present in the result set. For example, if a string column in a result set contains the values "Bill", "Jack", and "Beverly", the value of max_length for the column will be 9. Result set values are returned as strings, so this length refers to the longest string representation of the values in the result, even for non-string columns. Because the max_length value can be determined only after all the rows have been seen, it is meaningful only for result sets created with mysql_store_result() (max_length is 0 for result sets created with mysql_use_result()).

+   unsigned int name_length, org_name_length, table_length, org_table_length, db_length, catalog_length, def_length
+   
+   The lengths of the name, org_name, table, org_table, db, catalog, and def members, respectively.

+   unsigned int flags
+   
+   The flags member specifies attributes for the columns. Within the flags value, attributes are represented by individual bits, which may be tested via