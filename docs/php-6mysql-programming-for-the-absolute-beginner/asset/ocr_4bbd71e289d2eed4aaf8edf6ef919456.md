# Making the Data Connection

The data connection is done in the typical way.

```
//prepare the query
$select = mysql_select_db("ph_6", $conn);
$sql = "SELECT * FROM adventure WHERE id = '$room'";
$result = mysql_query($sql) or die (mysql_error());
```

I then make an ordinary connection to the database and choose the record pertaining to the current room number. That query will be stored in the $mainRow variable as an associative array.

Do not interpolate variables from user input into SQL queries unless you have run the string through the mysql_real_escape_string() function first. Running unchecked values sets you up for SQL injection attacks.

# Generating Variables for the Code

Most of the program writes the HTML for the current record to the screen. To make things simple, I created some variables for anything that might be tricky.

```
$mainRow = mysql_fetch_assoc($result);
$theText = $mainRow["description"];
$northButton = buildButton("north");
$eastButton = buildButton("east");
$westButton = buildButton("west");
$southButton = buildButton("south");
$roomName = $mainRow["name"];
```

I stored the description field of the current row into a variable named $theText. I made a similar variable for the room name.

# IN THE REAL WORLD

It isn't strictly necessary to store the description field in a variable. I've found that interpolating associative array values can be a little tricky. In general, I like to copy an associative value to some temporary variable if I'm going to interpolate it. It's just a lot easier that way.