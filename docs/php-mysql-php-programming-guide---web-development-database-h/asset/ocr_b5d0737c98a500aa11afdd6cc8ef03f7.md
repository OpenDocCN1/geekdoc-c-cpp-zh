```
<?php
include 'config.php';
include 'opendb.php';
?>
```

# Closing the Connection:

As soon as the script gets executed, the opened connection will be closed. But it is recommended that you call the mysql_close() function such that the connection is closed explicitly. This function call can also be placed in a file closedb.php.

Source code: closedb.phps

```
<?php
// All a closedb.php does is
// it closes the MySQL database connection
mysqli_close($conn);
?>
```

Since the opening routines, closing routines and the database configuration are placed in separate files, the PHP script that is using MySQL looks as follows:

```
<?php
include 'config.php';
include 'opendb.php';
// perform insert, select etc.
include 'closedb.php';
?>
```

Thus, a connection to MySQL can be opened and closed using PHP.