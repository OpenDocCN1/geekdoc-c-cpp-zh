The syntax for using the UPDATE statement for updating the data from the table is given below

```
UPDATE table_name
SET column1=value, column2=value2,...
WHERE some_column=some_value; Only the records which
satisfy the given condition that is specified in the WHERE clause
will be updated.
```

Here is the "customers" table:

| customer_id | first_name | last_name | email_id |
|---|---|---|---|
| 1 | pete | henry | petehenry@gmail.com |
| 2 | shanks | Watson | shanksWatson@gmail.com |
| 3 | luffy | Abrol | luffyAbrol@gmail.com |

Example: Using Object oriented MySQLi to update records in a table:

The following example updates the name Pete Henry to Pete Ellison and the email id to peteEllison@gmail.com from the original table:

```
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "Our_Customers";
// Create connection
$conn = new mysqli($servername, $username, $password,
$dbname);
// Check connection
if ($conn->connect_error) {
die("Connection failed: " . $conn->connect_error);
}
```