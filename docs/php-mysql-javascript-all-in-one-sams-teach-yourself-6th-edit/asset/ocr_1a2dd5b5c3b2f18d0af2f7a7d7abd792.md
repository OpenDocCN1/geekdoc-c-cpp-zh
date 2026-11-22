```
LISTING 21.3 The Complete Calendar Display Script
1: <?php
2: define("ADATE", (60*60*24));
3: if ((!isset($_POST['month'])) || (!isset($_POST['year']))) {
4:     $nowArray = getdate();
5:     $Month = $nowArray['mon'];
6:     $Year = $nowArray['year'];
7: } else {
8:     $Month = $_POST['month'];
9:     $Year = $_POST['year'];
10: }
11: $start = mktime (12, 0, 0, $month, 1, $year);
12: $firstDayArray = getdate($start);
13: ?>
14: <!DOCTYPE html>
15: <html>
16: <head>
17:     <title><?php echo "Calendar: ",$firstDayArray['month']."</title>";
18:     ",$firstDayArray['year']; ?><title>
19:     <style type="text/css">
20:     table {
21:         border: 1px solid black;
22:         border-collapse: collapse;
23:     }
24:     th {
25:         border: 1px solid black;
26:         padding: 6px;
27:         font-weight: bold;
28:         background: #ccc;
29:     }
30:     td {
31:         border: 1px solid black;
32:         padding: 6px;
33:         vertical-align: top;
34:         width: 100px;
35:     }
36:     </style>
37: </head>
38: <body>
39:     <h1>Select a Month/Year Combination</h1>
40:     <form method="post" action="<?php echo $_SERVER['PHP_SELF']; ?>">
41:     <select name="month">
42:     <?php
43:     $Months = Array("January", "February", "March", "April", "May",
44:     "June", "July", "August", "September", "October", "November", "December");
45:     for ($x=1; $x <= count($months); $x++) {
46:     echo "<option value=\"$x\">";
```