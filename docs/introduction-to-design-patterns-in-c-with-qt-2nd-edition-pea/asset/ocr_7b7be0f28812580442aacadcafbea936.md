The testcase, excerpted in Example 18.7, scans a directory of your choice, as set by an environment variable, TESTTRACKS, and adds metadata for each mp3 file found to the table model. It is included in the source tarball from our [dist] directory.

# 18.4 Review Questions

+   1. Which database is included with Qt on all platforms?
+   2. How can you determine what databases are supported by your version of Qt?
+   3. What is QSqlDatabase an abstraction for: a file, connection, user, or table?
+   4. What is the difference between a DDL query and a regular query?
+   5. Why are prepared queries preferred over regular queries?
+   6. What would be a better name for the class QSqlDatabase?
+   7. If the database driver’s hasFeature(QSqlDriver::PreparedQueries) reports false, can you use prepared queries?
+   8. Can a non-DDL query modify table rows?