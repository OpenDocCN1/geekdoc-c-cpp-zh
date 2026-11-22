+   array errorInfo (void)
+   
+   This is similar to errorInfo() for PDO objects but applies to operations on PDOStatement objects.
+   
+   For an example, see the description of errorCode().

+   bool execute ([array $params])
+   
+   Executes a prepared statement and returns TRUE for success or FALSE for failure.
+   
+   If the statement contains placeholders, you should either bind data values to them before invoking execute(), or else pass the data values as parameters to execute().
+   
+   For examples, see the descriptions of prepare(), bindParam(), and bindValue().

+   mixed fetch ([int $fetch_mode [, int $cursor_orientation [, int $cursor_offset]]])
+   
+   Returns the next row of the result set as an array, or FALSE if there are no more rows. The row is returned in the format determined by the statement handle's fetch mode, or by the $fetch_mode argument if present. The default fetch mode is PDO::FETCH_BOTH unless it has been changed by calling setFetchMode() or the statement handle was obtained by a call to $dbh->query() for which a fetch mode was passed. Section 1.3.4, "PDO Constants," (online) lists some of the allowable fetch modes.
+   
+   The $cursor_orientation and $cursor_offset are used to control scrollable cursors. These two arguments do not apply to MySQL, which does not support scrollable cursors.
+   
+   ```
+   $sth = $dbh->query("SELECT last_name, first_name FROM president");
+   while ($row = $sth->fetch ()) {
+       printf ("%s is\n", $row[0], $row[0]);
+   }
+   ```

+   array fetchAll ([int $fetch_mode [, int $column_index = 0 [, array $constructor_args]]])
+   
+   Returns any remaining rows of the result set as an array of rows. The fetch mode for the rows is determined the same way as for fetch().
+   
+   ```
+   $sth = $dbh->query("SELECT last_name, first_name FROM president");
+   $rows = $sth->fetchAll ();
+   foreach ($rows as $row)
+       printf ("%s is\n", $row[0], $row[0]);
+   ```
+   
+   If the fetch mode is PDO::FETCH_COLUMN, fetchAll() returns an array containing the values from the column of the result set specified by $column_index. Column numbers begin with 0.