
## Building the Foreign Key List Box

If a field is a foreign key reference, it is necessary to build a list box containing some sort of meaningful value the user can read. Since I need this capability in a couple of places (and smartRToEdit() is already pretty complex, I build a new function called fieldToList(). This function (explained in detail later in the “Building a List Box from a Field” section of this chapter) builds a drop-down HTML list based on a table and field name. Rather than worrying about the details of the fieldToList() function here, I simply figured out what parameters it would need and printed that function’s results.

## Working with Regular Fields

Any field that is not a primary or foreign key is handled by the else clause, which prints out an rToEdit()-style textbox for user input. This textbox handles all fields that allow ordinary user input, but will not trap for certain errors (such as string data being placed in numeric fields or data longer than the underlying field accepts). These would be good code improvement. If the data designer did not name foreign key references according to my convention, those fields are still editable with a textbox, but the errors that could happen with rToEdit() are worth concern.

> These special fields would also be terrific places to use the advanced filtering techniques of filter_input, which can help you verify that an input is a valid e-mail address, integer, or other format.

## Committing a Record Update

The end result of either rToEdit() or smartRToEdit() is an HTML form containing a table name and a bunch of field names and values. The updateRecord.php takes these values and converts them into arrays before calling the updateRec() function. It’s much easier to work with the fields and values as arrays than in the somewhat amorphous context they embody after smartRToEdit() or rToEdit().

```php
function updateRec($tableName, $fields, $vals){
//expects name of a record, fields array values array
//updates database with new values

global $dbConn;

$output = "";
$keyName = $fields[0];
$keyVal = $vals[0];

$query = "";

$query .= "UPDATE $tableName SET \n";
for ($i = 1; $i < count($fields); $i++){
    $query .= $fields[$i];
    $query .= " = ";
    $query .= $vals[$i];
    $query .= ",\n";
} // end for loop

//remove last comma from output
$query = substr($query, 0, strlen($query) - 2);

$query .= "\nWHERE $keyName = '$keyVal'";

$result = mysql_query($query, $dbConn);
if ($result){
    $query = "SELECT * FROM $tableName WHERE $keyName = '$keyVal'";
    $output .= "<h1>update successful</h1>\n";
    $output .= "<h2>new value of record:</h2>";
    $output .= qToTable($query);
} else {
    $output .= "<h3>there was a problem...</h3><pre>$query</pre>\n";
} // end if
return $output;
} // end updateRec
```

The primary job of updateRec() is to build an SQL UPDATE statement based on the parameters passed to it. It is expecting a table name, an array containing field names, and another array containing field values. The UPDATE statement is primarily a list of field names and values, which can be easily obtained with a for loop stepping through the $fields and $vals arrays.

Once the query has been created, it is submitted to the database. The success or failure of the update is reported back to the user.

## Deleting a Record

Deleting a record is actually pretty easy compared to adding or updating. All that's necessary is the table name, key field name, and key field value. The deleteRec() function accepts these parameters and uses them to build an SQL DELETE statement. As usual, the success or failure of the operation is returned as part of the output string.

```php
function delRec ($table, $keyName, $keyVal){
//deletes $keyVal record from $table
global $dbConn;
$output = "";
$query = "DELETE from $table WHERE $keyName = '$keyVal'";
//print "query is $query<br>\n";
$result = mysql_query($query, $dbConn);
if ($result){
$output = "<h3>Record successfully deleted</h3>\n";
} else {
$output = "<h3>Error deleting record</h3>\n";
} //end if
return $output;
} // end delRec
```

## Adding a Record

Adding a new record is much like editing a record. It is a two-step process. The first screen builds a page in which you can add a record. I used techniques from the smartRToEdit() function to ensure the primary and foreign key references are edited appropriately.

```php
function tToAdd($tableName){
//given table name, generates HTML form to add an entry to the
//table. Works like smartRToEdit in recognizing foreign keys
global $dbConn;
$output = "";
//process a query just to get field names
$query = "SELECT * FROM $tableName";
$result = mysql_query($query, $dbConn) or die(mysql_error());
$output .= <<<HERE
<form action = "processAdd.php"
method = "post">
<fieldset>
<dl>
<dt>Field</dt>
<dd>Value</dd>
HERE;
$fieldNum = 0;
while ($theField = mysql_fetch_field($result)){
$fieldName = $theField->name;
if ($fieldNum == 0){
//it's the primary key field. It'll be autoNumber
$output .= <<<HERE
<dt>$fieldName</dt>
<dd>AUTONUMBER
<input type = "hidden"
name = "$fieldName"
value = "null">
</dd>
HERE;
} else if (preg_match("/(.* )ID$/", $fieldName, $match)) {
//it's a foreign key reference. Use fieldToList to get
//a select object for this field
$valList = fieldToList($match[1],$fieldName, 0, "name");
$output .= <<<HERE
<dt>$fieldName</dt>
<dd>$valList</dd>
HERE;
} else {
//it's an ordinary field. Print a text box
$output .= <<<HERE
<dt>$fieldName</dt>
<dd><input type = "text"
name = "$fieldName"
value = "">
</dd>
HERE;
  } // end if
  $fieldNum++;
} // end while
$output .= <<<HERE
</dl>

<input type = "hidden"
       name = "tableName"
       value = "$tableName">
<button type = "submit">
add record
</button>
</fieldset>
</form>
HERE;

return $output;
} // end tToAdd
```

The INSERT statement that this function creates uses NULL as the primary key value, because all tables in the system are set to AUTO_INCREMENT. I used the same regular expression trick as in smartRToEdit() to recognize foreign key references. If they exist, I built a drop-down list with fieldToList() to display all possible values for that field and send an appropriate key. Any field not recognized as a primary or foreign key will have an ordinary textbox.

## Processing an Added Record

The tToAdd() function sends its results to processAdd.php, which reorganizes the data much like updateRecord.php. The field names and values are converted to arrays, which are passed to the procAdd() function.

```php
function procAdd($tableName, $fields, $vals){
  //generates INSERT query, applies to database
  global $dbConn;

  $output = "";
  $query = "INSERT into $tableName VALUES (";

  foreach ($vals as $theValue){
      $query .= "'$theValue', ";
  } // end foreach

  //trim off trailing space and comma
  $query = substr($query, 0, strlen($query) - 2);

  $query .= ")";

  $output = "query is $query<br>\n";

  $result = mysql_query($query, $dbConn);
  if ($result){
      $output .= "<h3>Record added</h3>\n";
  } else {
      $output .= "<h3>There was an error</h3>\n";
  } // end if
  return $output;
} // end procAdd
```

The main job of procAdd() is to build an SQL INSERT statement using the results of tToAdd(). This insert is passed to the database and the user receives a report about the insertion attempt's outcome.

## BUILDING A LIST BOX FROM A FIELD

Both smartRToEdit() and tToAdd() need drop-down HTML lists following a specific pattern. In both cases, I needed to build a list that allows the user to select a key value based on some other field in the record. This list should be set so any value in the list can be indicated as the currently selected value. The fieldToList() function takes four parameters and uses them to build exactly such a list.

```php
function fieldToList($tableName, $keyName, $keyVal, $fieldName){
    //given table and field, generates an HTML select structure
    //named $keyName. values will be key field of table, but
    //text will come from the $fieldName value.
    //$keyVal indicates which element is currently selected

    global $dbConn;
    $output = "";
    $query = "SELECT $keyName, $fieldName FROM $tableName";
```
