
What if your query contains calculated columns? For example, you might issue a query that returns values that are calculated as the result of an expression:

```
SELECT CONCAT(first_name, ' ', last_name) FROM president
```

A query that is written like that is unsuitable when fetching rows as objects. The name of the selected column is the expression itself, which isn't a legal property name. However, you can supply a legal name by giving the column an alias. The following query aliases the column as full_name:

```
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM president
```

If you fetch each row from that query as an object, the alias allows the column to be accessed as $row->full_name.

The preceding examples use a row-fetching loop of this form that assigns each row to the $row variable:

```
while ($row = $sth->fetch ([{fetch_mode}]))
... handle row ...
```

However, there are other ways to fetch rows. One is to fetch an array and assign the result to a list of variables. For example, to assign the last_name and first_name columns to variables named $ln and $fn and print the names in first name, last name order, do this:

```
$stmt = 'SELECT last_name, first_name FROM president';
$sth = $dbh->query ($stmt);
while (list ($ln, $fn) = $sth->fetch (PDO::FETCH_NUM))
print ("$fn $ln\n");
```

The variables can have any legal names you like, but their order in the list() must correspond to the order of the columns selected by the query.

It's also possible to retrieve individual column values directly into PHP variables. To do this, bind columns of the result set to variables using bindColumn(), and fetch rows using the PDO::FETCH_BOUND fetch mode. That causes fetch() to return TRUE while rows remain, and to assign column values to the bound variables for each row fetched:

```
$stmt = 'SELECT last_name, first_name FROM president';
$sth = $dbh->query ($stmt);
$sth->bindColumn (1, $ln);
$sth->bindColumn (2, $fn);
while ($sth->fetch (PDO::FETCH_BOUND))
printf ("$fn $ln\n", $fn, $ln);
```

To fetch all rows at once into an array, use fetchAll():

```
$rows = $sth->fetchAll ();
```

Like fetch(), fetchAll() uses the default fetch mode, or accepts an explicit fetch-mode argument.

A statement handle can be used as an iterator without invoking fetch() explicitly:

```
foreach ($sth as $row)
printf ("%s %s\n", $row['first_name'], $row['last_name']);
```

The default fetch mode determines how the rows are returned.

## 9.1.5 Testing for NULL Values in Query Results

PHP represents the SQL NULL value in result sets using the PHP NULL value. One way to check for NULL in a column value returned from a SELECT query is to use the `is_null()` function. The following example selects names and prints names and email addresses from the member table, printing “No email address available” if the address is NULL:

```
$stmt = "SELECT last_name, first_name, email FROM member";
$sth = $dbh->query ($stmt);
while (list ($last_name, $first_name, $email) = $sth->fetch (PDO::FETCH_NUM))
{
    printf ("Name: %s, Email: ", $first_name, $last_name);
    if (is_null ($email))
        print ("No email address available");
    else
        print ($email);
    print ("\n");
}
```

You can also test for SQL NULL values by comparing a value to the PHP NULL constant using the === identically-equal-to operator:

```
if ($email === NULL)
    print ('No email address available');
else
    print ($email);
```

PHP NULL is the same as an unset value, so `isset()` provides another way to test for NULL values:

```
if (!isset ($email))
    print ('No email address available');
else
    print ($email);
```

## 9.1.6 Using Prepared Statements

The `exec()` and `query()` methods described earlier execute SQL statements and return their results immediately. PDO can also prepare and execute statements in separate steps. Use the database handle with `prepare()` to obtain a statement handle, and use the statement handle to execute the statement:

```
$sth = $dbh->prepare ($stmt);
$sth->execute ();
```

After executing the statement, if it modifies rows, you can get the rows-affected count by invoking rowCount ():

```
$count = $sth->rowCount ();
```

If the statement returns rows, count them as you fetch them. (rowCount () applies only to statements that modify rows.)

Prepared statements provide some important capabilities:

- Statement strings can contain placeholders rather than literal data values. After preparing a statement, bind specific data values to the placeholders prior to execution, and PDO takes care of any handling needed to escape or quote special characters or NULL values. There are several ways to bind values to placeholders, as described in Section 9.1.7, “Using Placeholders to Handle Data Quoting Issues.”

- A prepared statement can be executed repeatedly. This avoids the preparation overhead for each execution, which is very useful for statements that you plan to execute multiple times because it can provide enhanced performance. For example, to insert multiple rows, you can prepare() an INSERT statement once. Then execute() it within a loop that supplies data values for individual rows each time through the loop, using placeholders to bind the values to the statement.

## 9.1.7 Using Placeholders to Handle Data Quoting Issues

It’s necessary to be aware of quoting issues when you’re constructing SQL statement strings in PHP, just as it is in other languages such as C and Perl. Suppose that you’re constructing a statement to insert a new row into a table. In the statement string, you might put quotes around each value to be inserted into a string column:

```
$last = "O'Malley";
$first = "Brian";
$expiration = "2013-09-01";
$stmt = "INSERT INTO member (last_name,first_name,expiration)
VALUES('$last','$first','$expiration')";
```

The value here is that one of the quoted values itself contains a quote (‘O’Malley), which results in a syntax error if you send the statement to the MySQL server. To deal with this in C, we could call mysql_real_escape_string() or mysql_escape_string(). In a Perl DBI script, we could use quote(). PDO has a database handle quote() method that accomplishes much the same objective. For example, a call to quote("O'Malley") returns the value ‘O’Malley’. To use quote() for statement construction, insert the value that it returns directly into the statement string, without adding any extra quotes yourself:

```
$last = $dbh->quote ("O'Malley");
$first = $dbh->quote ("Brian");
$expiration = $dbh->quote ("2013-09-01");
$stmt = "INSERT INTO member (last_name,first_name,expiration)
VALUES($last,$first,$expiration)";
```

Unfortunately, quote() has some shortcomings that reduce its usefulness in comparison to its DBI counterpart of the same name:

- It is not implemented for all drivers, in which case it returns FALSE rather than a quoted string.

- For a value of NULL, you'd want to insert the word "NULL" into the statement string without any surrounding quotes. But if you pass NULL to quote(), it returns the empty string ( ''). To deal with this, you must either know somehow what a value is, or test it and handle it differently depending on whether it represents a NULL value. This gets messy quickly.

Because of these deficiencies, I recommend avoiding quote() except perhaps when you know you'll be working only with non-NULL string-valued data. A better approach is to use prepared statements. Then you can specify placeholders in SQL statements and let PDO do all the quoting for you. To indicate where data values should go when you prepare an SQL statement, use '?' characters as placeholder markers. Then supply the data values as an array of parameters to the statement when you execute it:

```
$stmt = "INSERT INTO member (last_name,first_name,expiration) VALUES(?,?,?)";
$sth = $dbh->prepare ($stmt);
$sth->execute (array ('O'Malley', 'Brian', '2003-09-01'));
```

PDO takes care of any handling required for special characters in strings, and correctly processes non-string values such as numbers and NULL.

A different way to supply the data values is to bind them to the placeholders individually with bindValue() before calling execute():

```
$stmt = "INSERT INTO member (last_name,first_name,expiration) VALUES(?,?,?)";
$sth = $dbh->prepare ($stmt);
$sth->bindValue (1, 'O'Malley');
$sth->bindValue (2, 'Brian');
$sth->bindValue (3, '2003-09-01');
$sth->execute ();
```

The preceding examples use positional '?' markers that are all the same and distinguished only by their position within the statement string. PDO also supports named-placeholder style in which a placeholder consists of a name preceded by a colon. Prepare the statement to be executed, and then pass to execute() an associative array of values that ties each value to the appropriate name:

```
$stmt = "INSERT INTO member (last_name,first_name,expiration)
VALUES(:last_name,:first_name,:expiration)";
$sth = $dbh->prepare ($stmt);
$sth->execute (array
    ':last_name' => 'O'Malley',
    ':first_name' => 'Brian',
    ':expiration' => '2003-09-01'
);
```
