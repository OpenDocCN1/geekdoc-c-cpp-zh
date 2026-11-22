# Supporting Scripts

This section describes programs placed on the McGraw-Hill Professional website to support this chapter.

+   The create_nds1.sql, create_nds2.sql, create_nds3.sql, create_nds4 .sql, create_nds5.sql, create_nds6.sql, and create_nds7.sql scripts support the “Native Dynamic SQL (NDS)” section of this chapter.

+   The create_dbmss_sql1.sql, create_dbmss_q12.sql, create_dbmss_q13 .sql, create_dbmss_q14.sql, create_dbmss_q15.sql, and create_dbmss_ sql17.sql scripts support the “DBMS_SQL Package” section of this chapter.

# Summary

This chapter has shown you how to leverage NDS and the dbms_sql package to create and execute dynamic SQL statements. You should now have a foundation on how you can use them in your PL/SQL applications.

# Mastery Check

The mastery check is a series of true-or-false and multiple-choice questions that let you confirm how well you understand the material in the chapter. You may check Appendix I for answers to these questions.

True or False:

+   1. ___ NDS supports dynamic DDL statements with bind variables.
+   2. ___ NDS supports static DDL statements.
+   3. ___ NDS supports dynamic DML statements with bind variables.
+   4. ___ NDS supports dynamic SELECT statements with a known set of columns.
+   5. ___ NDS supports dynamic PL/SQL anonymous blocks.
+   6. ___ NDS supports string literals with an embedded colon (:).
+   7. ___ NDS statements with an unknown number of inputs rely on the dbms_sql package.
+   8. ___ Without NDS, you must explicitly use the dbms_sql package to open a cursor.
+   9. ___ With an unknown set of dynamic inputs, you must parse, execute, and fetch results with functions and procedures found in the dbms_sql package.
+   10. ___ You only need to define columns and bind variables to retrieve SELECT-list values from a dynamic query with the dbms_sql package.