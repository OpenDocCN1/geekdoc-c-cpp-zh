```
$sql = "UPDATE Customers SET last_name='Ellison',email_id='peteEllison@gmail.com' WHERE customer_id=1";
if ($conn->query($sql) == TRUE) {
echo "Record successfully updated";
} else {
echo "Error updating record: " . $conn->error;
}
$conn->close();
?>
```

The Customer table now looks as follows:

| customer_id | first_name | last_name | email_id |
|---|---|---|---|
| 1 | pete | Ellison | peteEllison@gmail.com |
| 2 | shanks | Watson | shanksWatson@gmail.com |
| 3 | luffy | Abrol | luffyAbrol@gmail.com |