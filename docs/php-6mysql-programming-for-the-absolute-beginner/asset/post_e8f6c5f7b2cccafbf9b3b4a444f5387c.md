
## Making the Data Connection

The data connection is done in the typical way.

```php
//prepare the query
$select = mysql_select_db("ph_6", $conn);
$sql = "SELECT * FROM adventure WHERE id = '$room'";
$result = mysql_query($sql) or die (mysql_error());
```

I then make an ordinary connection to the database and choose the record pertaining to the current room number. That query will be stored in the $mainRow variable as an associative array.

Do not interpolate variables from user input into SQL queries unless you have run the string through the mysql_real_escape_string() function first. Running unchecked values sets you up for SQL injection attacks.

## Generating Variables for the Code

Most of the program writes the HTML for the current record to the screen. To make things simple, I created some variables for anything that might be tricky.

```php
$mainRow = mysql_fetch_assoc($result);
$theText = $mainRow["description"];
$northButton = buildButton("north");
$eastButton = buildButton("east");
$westButton = buildButton("west");
$southButton = buildButton("south");
$roomName = $mainRow["name"];
```

I stored the description field of the current row into a variable named $theText. I made a similar variable for the room name.

## IN THE REAL WORLD

It isn't strictly necessary to store the description field in a variable. I've found that interpolating associative array values can be a little tricky. In general, I like to copy an associative value to some temporary variable if I'm going to interpolate it. It's just a lot easier that way.

The button variables are a little different. I decided to create an HTML option button to represent each of the places the user could go. I use a custom function called buildButton() to make each button.

## Writing the buildButton() Function

The procedure for building the buttons is repetitive enough to warrant a function. Each button is a radio button corresponding to a direction. The radio button will have a value that comes from the corresponding direction value from the current record. If the north field of the current record is 12 (meaning if the user goes North, load the data in record 12), the radio button's value should be 12.

The trickier thing is getting the appropriate label. The next room's ID is all that's stored in the current record. If you want to display the room's name, you must make another query to the database. That's exactly what the buildButton() function does:

```php
function buildButton($dir){
//builds a button for the specified direction
global $mainRow, $conn;
$newID = $mainRow[$dir];
//print "newID is $newID";
$query = "SELECT name FROM adventure WHERE id = $newID";
$result = mysql_query($query, $conn);
$row = mysql_fetch_assoc($result);
$roomName = $row["name"];

$buttonText = <<< HERE
<input type = "radio"
name = "room" />$roomName
value = "$newID" />$roomName

HERE;

return $buttonText;

} // end build button
```

The function follows these steps:

- Borrows the $mainRow array (which holds the value of the main record this page is about) and the data connection in $conn.
- Pulls the ID for this button from the $mainRow array and stores it in a local variable. The buildButton() function requires a direction name sent as a parameter. This direction should be the field name for one of the direction fields.
- Repeats the query creation process, building a query that requests only the row associated with the new ID.
- Pulls the room name from that array. Once that’s done, it’s easy to build the radio button text. The radio button is called room, so the next time this program is called, the $room variable corresponds to the user-selected radio button.

Of course, all this assumes that the data in the database is correct. If there is an incorrect value in the database, the program will not act properly. It might crash, it might send the user to the wrong room, or it could end up with a blank screen. Be sure to thoroughly test your data.

## Finishing the HTML

All that’s left is adding a Submit button to the form and closing the form and HTML. The amazing thing is, that’s all you need. This code alone is enough to let the user play this game. It takes some effort to set up the data structure, but then all you do is provide a link to the first record (by calling showSegment.php without any parameters). The program will keep calling itself.

## VIEWING AND SELECTING RECORDS

I suppose you could stop there, because the game is working, but the really great thing about this structure is how flexible it is. It doesn’t take much more work to create an editor that lets you add and modify records.

This actually requires three different PHP programs. The first, shown in Figure 10.5, prints out a summary of the entire game and allows the user to edit any node.

![](img/0491b556bd59d854a92ff3f00714cc3a_400_0.png)

FIGURE 10.5 The listSegments.php program lists all the data and allows the user to choose a record for editing.

The code for the listSegments.php program is actually quite similar to the showAdventure.php program you saw before. It's simply cleaned up a bit to put the data in tables and has a form to call an editor when the user selects a record to modify.

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<link rel = "stylesheet"
type = "text/css"
href = "listSegments.css" />
<title>List Segments</title>
</head>
<body>
<h1>List Segments</h1>
<?php
connect();

$sql = "SELECT * FROM adventure";
$result = mysql_query($sql) or die(mysql_error());

while ($row = mysql_fetch_assoc($result)){
    print <<<HERE
    <form action = "editSegment.php"
        method = "post">
    <table border = "1">

HERE;
    // print "<table border = \"1\">\n";

    foreach($row as $key=>$value){
        //print "$key: $value<br>\n";
        $roomNum = $row["id"];
        print <<<HERE
    <tr>
        <th>$key</th>
        <td>$value</td>
    </tr>

HERE;
    } // end foreach
    print <<<HERE
    <tr>
        <td colspan = "2">
        <input type = "hidden"
            name = "room"
            value = "$roomNum" />
        <button type = "submit">
        edit this room
        </button>
        </td>
    </tr>
    </table>

</form>
HERE;
} // end while

function connect(){
global $conn, $Select;
$conn = mysql_connect("localhost", "root", "xfdaio") or die(mysql_error());
$Select = mysql_select_db("ph_6", $conn);
} // end function

?>
</body>
</html>
```

The entire program is contained in a form, which calls editSegment.php when activated. The program opens a data connection and pulls all elements from the database. It builds a form for each record inside an HTML table. Each form has a hidden field with the room number, and a Submit button.

![](img/0491b556bd59d854a92ff3f00714cc3a_402_0.png)

This is a really sneaky trick, but a good one. One web page can have any number of forms on it. Only the one that's submitted counts. So, even though my forms don't really have a lot of information (just the room number), the room number of only the form that was activated will get to the next program.

## Editing the Record

When the user has chosen a record from listSegments.php, the editSegment.php program (shown in Figure 10.6) swings into action.

It's important to understand that the editSegment program doesn't actually change the record in the database. Instead, it pulls up a form containing the requested record's current values and allows the user to determine the new values. The editSegment page is another form. When the user submits this form, control is passed to one more program, which actually modifies the database. The code for editSegment is very similar to the code that displays a segment in play mode. The primary difference is that all the record data goes into editable fields.

![](img/0491b556bd59d854a92ff3f00714cc3a_403_0.png)

FIGURE 10.6 The editSegment.php program displays data from a requested record and lets the user manipulate that data.

Take a careful look at how the game developer can select a room to go into for each position. A drop-down menu shows all the existing room names. This device allows the game developer to work directly with room names even though the database will be much more concerned with room numbers.

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<link rel = "stylesheet"
type = "text/css"
href = "listSegments.css" />
<title>Edit Segment</title>
<style type = "text/css">
body {
color:red
}
td {
color: white;
background-color: blue;
width: 20%;
```
