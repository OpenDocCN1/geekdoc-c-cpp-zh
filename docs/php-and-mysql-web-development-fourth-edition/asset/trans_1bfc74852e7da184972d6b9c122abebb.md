

FALSE if statement preparation fails. To execute the statement, invoke the statement handle's execute() method.

```
$sth = $dbh->prepare('INSERT INTO absence (student_id, date) VALUES (?, ?)');
```

```
$sth->execute (array (7, '2008-10-01'));
```

```
$sth->execute (array (18, '2008-10-03'));
```

The statement may contain placeholders in either positional or named format. Data values should be bound to the placeholders before invoking execute() or passed to execute(). For additional examples, see the descriptions of bindParam() and bindValue() in Section 1.3.2, "PDOStatement Object Methods" (online).

The $options array, if given, specifies key/value pairs for setting attributes of the statement handle produced by prepare().

- PDOStatement

### query ( string Statement [, fetch_mode_option ] ... )

Executes the SQL statement passed in the first argument and returns a PDOStatement statement handle to use for accessing the result set, or FALSE if an error occurs.

```
$sth = $dbh->query('SELECT last_name, first_name FROM president');
```

```
while ($row = $sth->fetch ()) {
```

```
printf ("%s %s\n", $row[0], $row[0]);
```

query() should be used for statements such as SELECT that produce a result set. For statements such as INSERT or DELETE that modify database contents, use exec() instead.

Any arguments following the first are treated as arguments to pass to setFetchMode() for the statement handle returned by query(). See the description of setFetchMode() for the allowable arguments. Alternatively, the fetch mode can be specified by calling setFetchMode() directly after query() returns, or by passing a mode to fetch(). The fetch mode determines the type of object returned by fetch().

It is also possible to use the PDOStatement object as an iterator without calling fetch():

```
foreach ($sth as $row)
```

```
printf ("%s %s\n", $row[0], $row[0]);
```

- string

### quote ( string $str [, int $param_type ])

Escapes any special characters in the string passed as the first argument (using the conventions required by the current driver), adds surrounding quotes, and returns the resulting string. Returns FALSE if the driver does not support this method.

```
$quoted_val = $dbh->quote (13);
$quoted_val2 = $dbh->quote ("it's a string");
```

The second argument may be specified to indicate the data type of the first argument. The default is PDO::PARAM_STR. See Section 1.3.4, "PDO Constants," (online) for a list of parameter type values.

quote() doesn't correctly handle NULL values; it returns an empty string rather than an unquoted word NULL. If your data values might be NULL, you're probably better off to take the approach of using placeholders and binding data values to them. Then PDO will properly handle any required special processing.

### bool rollback (void)

Rolls back the current transaction and restores the autocommit mode. Returns TRUE for success or FALSE for failure.

For an example, see the description of beginTransaction ().

### bool setAttribute (int $attr, mixed $value)

Sets an attribute for the database handle. The first argument names the attribute and the second provides its value. Returns TRUE for success or FALSE for failure.

Section 1.3.4, "PDO Constants," (online) lists some of the attributes that can be set with setAttribute ().

```
$dbh->setAttribute (PDO::ATTR_ERRMODE, PDO::ERRMODE_WARNING);
$dbh->setAttribute (PDO::ATTR_AUTOCOMMIT, true);
```

## 1.3.2 PDOStatement Object Methods

A PDOStatement object represents a statement handle returned by the query() or prepare() database-handle methods. Statement handles have methods for operations such as executing statements, accessing statement metadata and result set contents, binding data values to prepared statements, and binding variables to result sets.

### bool bindColumn (mixed $column, mixed $var [, int $type [, int $len [, mixed $options]]])

Binds a column of a result set to a PHP variable, so that fetching a row sets the variable to the column value for the row. (Fetch the rows using a fetch mode of PDO::FETCH_BOUND.) Returns TRUE for success or FALSE for failure.

The $column value can be given as a column number (beginning with 1) or column name (in the lettercase returned by the driver). $var is the PHP variable to which column values should be bound for each row fetch operation. $type specifies the data type of the column. The default is PDO::PARAM_STR. See Section 1.3.4, "PDO Constants," (online) for a list of parameter type values.

The $len and $options values are specified the same way as for bindParam().

```
$sth = $dbh->query("SELECT last_name, first_name FROM president");
$sth->bindColumn("Last_name", $_name); # specify column by name
$sth->bindColumn(2, $first_name); # specify column by position
while ($sth->fetch(PDO::FETCH_BOUND)) {
    printf("%s \n", $first_name, $_name);
}
```

### bool bindParam (mixed $column, mixed $var [, int $type [, int $len [, mixed $options]]])

Binds a PHP variable to a placeholder in a prepared statement. Returns TRUE for success or FALSE for failure. To provide a value for the placeholder, assign it to the variable before calling execute().

The $column value can be given as a placeholder number (beginning with 1) or a placeholder name in the statement string (a name preceded by a colon). $var is the PHP variable to be bound to the placeholder.

Type specifies the data type of the column. The default is PDO::PARAM_STR. See Section 1.3.4, "PDO Constants," (online) for a list of parameter type values. If a placeholder is associated with an INOUT stored procedure parameter, OR the type with PDO::INPUT_OUTPUT (for example, PDO::PARAM_INT|PDO::INPUT_OUTPUT). $len indicates the length of the data type. If a placeholder is associated with an OUT stored procedure parameter, you should provide an explicit length.

$options provides data for the driver.

```
$sth = $dbh->prepare("INSERT INTO absence (student_id, date) VALUES (:id, :date)");
$sth->bindParam(':id', $student_id);
$sth->bindParam(':date', $date);
$student_id = 7;
$date = "2008-01-01";
$sth->execute();
$student_id = 18;
$date = "2008-10-03";
$sth->execute();
```

### bool bindValue ( mixed $column, mixed $value [, int $type ] )

Binds a value to a placeholder in a prepared statement. Returns `TRUE` for success or `FALSE` for failure. The value will be used for the next call to `execute()`.

The `$column` and `$value` parameters are specified the same way as for `bindParam()`.

```
$sth = $dbh->prepare ("INSERT INTO absence (student_id, date) VALUES (?, ?)");
$sth->bindValue (1, 7);
$sth->bindValue (2, "2008-10-01");
$sth->execute ();
$sth->bindValue (1, 18);
$sth->bindValue (2, "2008-10-03");
$sth->execute ();
```

### bool closeCursor ( void )

Releases resources associated with the statement. Returns `TRUE` for success or `FALSE` for failure. This method can be used if you want to execute a statement again but have not fetched the entire result set currently associated with the statement handle. (For MySQL, this should not be necessary because the driver retrieves any un-fetched part of the result set as necessary, but that might not be true for other drivers.)

### int columnCount ( void )

Returns the number of columns in the result set produced by executing a statement. This value is 0 if the statement has not been executed or did not produce a result set.

```
$sth = $dbh->query ("SELECT * FROM president");
printf ("Number of columns in result set: %d\n", $sth->columnCount ());
```

### string errorCode ( void )

This is similar to `errorCode()` for PDO objects but applies to operations on PDOStatement objects.

```
if ($sth->execute() == false) {
    print ("Could not execute statement.\n");
    print ("errorCode = " . $sth->errorCode () . "\n");
    print ("errorInfo = " . join (", ", $sth->errorInfo ()) . "\n");
}
```

### array errorInfo (void)

This is similar to errorInfo() for PDO objects but applies to operations on PDOStatement objects.

For an example, see the description of errorCode().

### bool execute ([array $params])

Executes a prepared statement and returns TRUE for success or FALSE for failure.

If the statement contains placeholders, you should either bind data values to them before invoking execute(), or else pass the data values as parameters to execute().

For examples, see the descriptions of prepare(), bindParam(), and bindValue().

### mixed fetch ([int $fetch_mode [, int $cursor_orientation [, int $cursor_offset]]])

Returns the next row of the result set as an array, or FALSE if there are no more rows. The row is returned in the format determined by the statement handle's fetch mode, or by the $fetch_mode argument if present. The default fetch mode is PDO::FETCH_BOTH unless it has been changed by calling setFetchMode() or the statement handle was obtained by a call to $dbh->query() for which a fetch mode was passed. Section 1.3.4, "PDO Constants," (online) lists some of the allowable fetch modes.

The $cursor_orientation and $cursor_offset are used to control scrollable cursors. These two arguments do not apply to MySQL, which does not support scrollable cursors.

```
$sth = $dbh->query("SELECT last_name, first_name FROM president");
while ($row = $sth->fetch ()) {
    printf ("%s is\n", $row[0], $row[0]);
}
```

### array fetchAll ([int $fetch_mode [, int $column_index = 0 [, array $constructor_args]]])

Returns any remaining rows of the result set as an array of rows. The fetch mode for the rows is determined the same way as for fetch().

```
$sth = $dbh->query("SELECT last_name, first_name FROM president");
$rows = $sth->fetchAll ();
foreach ($rows as $row)
    printf ("%s is\n", $row[0], $row[0]);
```

If the fetch mode is PDO::FETCH_COLUMN, fetchAll() returns an array containing the values from the column of the result set specified by $column_index. Column numbers begin with 0.

