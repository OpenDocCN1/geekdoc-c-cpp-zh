created in lines 14-24, and an INSERT statement is created and issued to add the event to the calendar_events table before continuing (lines 29-34).

# LISTING 21.5 Showing Events/Adding Events via a Pop-Up

```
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
12: if (isset($_POST['
13: //create database-safe strings
14: $safe_m = mysqli_real_escape_string($mysqli, $_POST['m']);
15: $safe_d = mysqli_real_escape_string($mysqli, $_POST['d']);
16: $safe_y = mysqli_real_escape_string($mysqli, $_POST['y']);
17: $safe_event_title = mysqli_real_escape_string($mysqli, $_POST['y']);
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
29: ".$safe_event_time_hh:
```