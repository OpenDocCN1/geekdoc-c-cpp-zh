```
```php
$query = "";

$query .= "UPDATE $tableName SET \\n";
for ($i = 1; $i < count($fields); $i++){
    $query .= $fields[$i];
    $query .= " = ";
    $query .= $vals[$i];
    $query .= ",\\n";
    $query .= ",\\n";
} // end for loop

//remove last comma from output
$query = substr($query, 0, strlen($query) - 2);

$query .= "\\nWHERE $keyName = '$keyVal'";

$result = mysql_query($query, $dbConn);
if ($result){
    $query = "SELECT * FROM $tableName WHERE $keyName = '$keyVal'";
    $output .= "<h1>update successful</h1>\\n";
    $output .= "<h2>new value of record:</h2>";
    $output .= qToTable($query);
} else {
    $output .= "<h3>there was a problem...</h3><pre>$query</pre>\\n";
} // end if
return $output;
} // end updateRec
```
```

The primary job of updateRec() is to build an SQL UPDATE statement based on the parameters passed to it. It is expecting a table name, an array containing field names, and another array containing field values. The UPDATE statement is primarily a list of field names and values, which can be easily obtained with a for loop stepping through the $fields and $vals arrays.

Once the query has been created, it is submitted to the database. The success or failure of the update is reported back to the user.

# ## Deleting a Record

Deleting a record is actually pretty easy compared to adding or updating. All that's necessary is the table name, key field name, and key field value. The deleteRec() function accepts these