

```php
AND year(event_start) = "'.$year.'" ORDER BY event_start";
$chkEvent_res = mysqli_query($mysqli, $chkEvent_sql)
    or die(mysqli_error($mysqli));

if (mysqli_num_rows($chkEvent_res) > 0) {
    while ($ev = mysqli_fetch_array($chkEvent_res)) {
        $event_title = stripslashes($ev['event_title']);
    }
} else {
    $event_title = "";
}

echo "<td><a href=\"javascript:eventWindow('event.php?m='.$month.
"&amp;d='.$dayArray['mday']."&amp;y='.$year.');\">".$dayArray['mday']."</a><br>".$event_title."</td>\n";

unset($event_title);

$start += $ADAY;
}
```

In Listing 21.4, you can see the entirely new script, which we'll call showcalendar_withevent.php.

## LISTING 21.4 Calendar Display Script with Entry-Related Modifications

```php
1: <?php
2: define("ADAY", (60*60*24));
3: if ((!isset($_POST['month'])) || (!isset($_POST['year']))) {
4:     $nowArray = getdate();
5:     $month = $nowArray['mon'];
6:     $year = $nowArray['year'];
7: } else {
8:     $month = $_POST['month'];
9:     $year = $_POST['year'];
10: }
11: ;
12: $start = mktime (12, 0, 0, $month, 1, $year);
13: $firstDayArray = getdate($start);
14: ?>
15: <!DOCTYPE HTML>
16: <html lang="en">
17: <head>
18: <title><?php echo "Calendar: ".$firstDayArray['month']."
19: ", ".$firstDayArray['year']; ?> </title>
20: <style type="text/css">
table {
    border: 1px solid black;
    border-collapse: collapse;
}
th {
    border: 1px solid black;
    padding: 6px;
    font-weight: bold;
    background: #ccc;
}
td {
    border: 1px solid black;
    padding: 6px;
    vertical-align: top;
    width: 100px;
}
</style>
</head>
<body>
<h1>Select a Month/Year Combination</h1>
<form method="post" action="<?php echo $_SERVER['PHP_SELF']; ?>">
<select name="month">
<?php
$months = Array("January", "February", "March", "April", "May", "June", "July",
    "August", "September", "October", "November", "December");
for ($x=1; $x <= count($months); $x++) {
    echo "<option value=\"$x\"";
    if ($x == $month) {
        echo " selected"
    }
    echo ">".$months[$x-1]."</option>";
}
?>
</select>
<select name="year">
<?php
for ($x=1990; $x<=2020; $x++) {
    echo "<option"
    if ($x == $year) {
        echo " selected"
    }
    echo ">$x</option>";
}
?>
</select>
66: <button type="submit" name="submit" value="submit">Go!</button>
67: </form>
68: <br>
69: <?php
70: $days = Array("Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat");
71: echo "<table><tr><td>";
72: foreach ($days as $day) {
73: echo "<th>".$day."</th>\n";
74: }
75: for ($count=0; $count < (6*7); $count++) {
76: $dayArray = getdate($start);
77: if (($count % 7) == 0) {
78: if ($dayArray["mon"] == $month) {
79: break;
80: }
81: else {
82: echo "</tr><tr>\n";
83: }
84: }
85: if ($count < $firstDayArray["wday"] || $dayArray["mon"] != $month) {
86: echo "<td>&nbsp;</td>\n";
87: } else {
88: $event_title = "";
89: $mysqli = mysqli_connect("localhost", "testuser", "somepass", "testDB");
90: $chkHEvent_sql = "SELECT event_title FROM calendar_events WHERE
91: month(event_start) = ".$month." AND
92: dayofmonth(event_start) = ".$dayArray["mday"]."
93: AND year(event_start) = ".$year." ORDER BY event_start";
94: $chkHEvent_res = mysqli_query($mysqli, $chkHEvent_sql)
95: or die(mysqli_error($mysqli));
96: if (mysqli_num_rows($chkHEvent_res) > 0) {
97: while ($sev = mysqli_fetch_array($chkHEvent_res)) {
98: $event_title .= stripslashes($sev["event_title"])."<br>";
99: }
100: } else {
101: $event_title = "";
102: }
103: echo "<td><a href=\"javascript:eventWindow('event.php?m=".$month.
104: "&amp;d=".$dayArray["mday"]."&amp;y=".$year.")\">".$dayArray["mday"]."</a>
105: <br>".$event_title."</td>\n";
106: unset($event_title);
107: $start += ADAY;
108: }
109: }
110: }
111: echo "</tr></table>";
112: //close connection to MySQL
113: mysqli_close($mysqli);
114: ?>
115: <script type="text/javascript">
116: function eventWindow(url) {
117: event.popupWin = window.open(url, 'event', 'resizable=yes,
118: scrollbars=yes, toolbar=no,width=400,height=400');
119: event.popupWin.opener = self;
120: }
121: </script>
122: </body>
123: </html>
```

In Figure 21.3, you can see the new calendar, including the representation of the event title on a date that, for illustrative purposes here, I've prepopulated with an event in the calendar_events table.

![](img/fd1a045802321d7c8ab685a617971216_569_0.png)

## FIGURE 21.3 Showing the calendar with an event.

All that remains is adding the all-in-one event .php script used in the pop-up window to display and also add an event to the calendar (on a particular day). Listing 21.5 contains all the necessary code; the fun part starts at line 8, which connects to the MySQL database. Line 11 checks whether the event entry form has been submitted; if it has, database-safe values are created in lines 14-24, and an INSERT statement is created and issued to add the event to the calendar_events table before continuing (lines 29-34).

## LISTING 21.5 Showing Events/Adding Events via a Pop-Up

```php
1: <!DOCTYPE html>
2: <html>
3: <head>
4: <title>Show/Add Events</title>
5: </head>
6: <body>
7: <h1>Show/Add Events</h1>
8: <?php
9: $mysqli = mysqli_connect("localhost", "testuser", "somepass", "testDB");
10:
11: // add any new event
12: if (isset($_POST['submit'])) {
13: //create database-safe strings
14: $safe_m = mysqli_real_escape_string($mysqli, $_POST['m']);
15: $safe_d = mysqli_real_escape_string($mysqli, $_POST['d']);
16: $safe_y = mysqli_real_escape_string($mysqli, $_POST['y']);
17: $safe_event_title = mysqli_real_escape_string($mysqli, $_POST['event_title']);
18: $safe_event_title = mysqli_real_escape_string($mysqli,
19: $_POST['event_title']);
20: $safe_event_shortdesc = mysqli_real_escape_string($mysqli,
21: $_POST['event_shortdesc']);
22: $safe_event_time_hh = mysqli_real_escape_string($mysqli,
23: $_POST['event_time_hh']);
24: $safe_event_time_mm = mysqli_real_escape_string($mysqli,
25: $_POST['event_time_mm']);
26: $safe_event_time_ss = mysqli_real_escape_string($mysqli,
27: $_POST['event_time_ss']);
28: $event_date = "$safe_y-$safe_m-$safe_d "
29: ".$safe_event_time_hh."
$safe_y = mysqli_real_escape_string($mysqli, $_GET['y']);
}

//show events for this day
$GetEvent_sql = "SELECT event_title, event_shortdesc,
date_format(event_start, '%l:%i %p') as fmt_date
FROM calendar_events WHERE month(event_start) =
"'.$safe_m.'" AND dayofmonth(event_start) =
"'.$safe_d.'" AND year(event_start) =
"'.$safe_y.'" ORDER BY event_start";
$GetEvent_res = mysqli_query($mysqli, $GetEvent_sql)
or die(mysqli_error($mysqli));

if (mysqli_num_rows($GetEvent_res) > 0) {
$event_txt = "<ul>";
while ($ev = mysqli_fetch_array($GetEvent_res)) {
$event_title = stripslashes($ev['event_title']);
$event_shortdesc = stripslashes($ev['event_shortdesc']);
$fmt_date = $ev['fmt_date'];
$event_txt .= "<li><strong>".$fmt_date."</strong>:"
"."<a href=\"event.php?eid=".$event_shortdesc.">".$event_title."</a></li>";
}
$event_txt .= "</ul>";
mysqli_free_result($GetEvent_res);
} else {
$event_txt = "";
}

// close connection to MySQL
mysqli_close($mysqli);

if ($event_txt == "") {
echo "<p><strong>Today's Events:</strong></p>";
echo $event_txt;
echo "<hr>";
}

// show form for adding an event
echo <<<END_OF_TEXT
<form method="post" action="<?php echo $_SERVER['PHP_SELF']; ?>">
<p><strong>Would you like to add an event?</strong><br>
Complete the form below and press the submit button to
add the event and refresh this window.</p>
<p><label for="event_title">Event Title:</label><br>
<input type="text" id="event_title" name="event_title"
size="25" maxlength="25"/></p>
<label for="event_shortdesc">Event Description:</label><br>
<input type="text" id="event_shortdesc" name="event_shortdesc"
       size="25" maxlength="255"/></p>
<fieldset>
<legend>Event Time (hh:mm) :</legend>
<select name="event_time_hh">
END_OF_TEXT;
for ($x=1; $x <= 24; $x++) {
    echo "<option value=\"$x\">$x</option>";
}
echo <<<END_OF_TEXT
</select> :
<select name="event_time_mm">
<option value="00">00</option>
<option value="15">15</option>
<option value="30">30</option>
<option value="45">45</option>
</select>
</fieldset>
<input type="hidden" name="m" value="$safe_m">
<input type="hidden" name="d" value="$safe_d">
<input type="hidden" name="y" value="$safe_y">
<button type="submit" name="submit" value="submit">Add Event</button>
</form>
END_OF_TEXT;
?>
</body>
</html>
```

Lines 45-52 create and issue the query and retrieve all records that correspond to events on this given day. The text block used to display entries is created in lines 54-67. However, users also need to see the form for adding an event, and this is built in lines 79-114, effectively the end of the script.

Figure 21.4 shows how a pop-up looks when a link is followed from the calendar and an entry is already present. In this example, we want to add another event on this day, so the form has been completed in preparation for adding the additional event.

