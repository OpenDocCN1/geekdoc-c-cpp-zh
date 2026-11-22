```
//Check connection
if ($conn->connect_error) {
die("Connection failed: " . $conn->connect_error);
}
// Create database
$sql = "CREATE DATABASE Our_Customers";
if ($conn->query($sql) === TRUE) {
echo "Database successfully created ";
} else {
echo "Error creating database: " . $conn->error;
}
$conn->close();
?>
```

You will need to specify the hostname (server name), username and
a password when creating a new database.