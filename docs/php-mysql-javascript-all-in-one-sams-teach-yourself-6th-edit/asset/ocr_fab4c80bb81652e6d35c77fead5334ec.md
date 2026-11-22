```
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
"&amp;d='.$dayArray['mday']."&amp;y='.$year.');">".$dayArray['mday']."</a><br>".$event_title."</td>\n";

unset($event_title);

$start += $ADAY;
}
```
```

In Listing 21.4, you can see the entirely new script, which we'll call showcalendar_withevent.php.

# LISTING 21.4 Calendar Display Script with Entry-Related Modifications

```
```php
1: <?php
2: define("ADAY", (60*60*24));
3: if ((!isset($_POST['month'])) || ((!isset($_POST['year']))) {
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
14: ?
15: <!DOCTYPE HTML>
16: <html lang="en">
17: <head>
18: <title><?php echo "Calendar: ".$firstDayArray['month']."
19: ", ".$firstDayArray['year']; ?> </title>
20: <style type="text/css">
```
```