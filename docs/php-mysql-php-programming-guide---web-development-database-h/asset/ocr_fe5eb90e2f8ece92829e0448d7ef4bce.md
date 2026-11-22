```
echo "Customer_id: " . $row["customer_id"]. " - First_Name: " . $row["first_name"]. "<br>";
} else {
echo "0 results";
}
$conn->close();
?>
```

The output is as follows:
Customer_id: 1 - First_Name: pete
Customer_id: 2 - First_Name: shanks
Customer_id: 3 - First_Name: luffy

# Deleting Data from MySQL Table using PHP

# DELETE STATEMENT:

To delete the records from a table, you can use the DELETE table. For using the DELETE statement the syntax is as follows.

```
DELETE FROM table_name
WHERE some_column = some_value;
```

There is the condition specified in the above WHERE clause. Only the records which satisfy the condition will be deleted.

Here is the "customers" table from our database:

| customer_id | first_name | last_name | email_id |
|---|---|---|---|
| 1 | Pete | Henry | PeteHenry@gmail.com |
| 2 | Shanks | Watson | ShanksWatson@gmail.com |
| 3 | Luffy | Abrol | LuffyAbrol@gmail.com |

Example: Using Object oriented MySQLi to delete records from a table: