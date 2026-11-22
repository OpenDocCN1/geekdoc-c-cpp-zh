```
66: <button type="submit" name="submit" value="submit">Go!</button>
67: </form>
68: <br>
69: <?php
70: $days = Array("Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat");
71: echo "<table><tr><td>";
72: foreach ($days as $day) {
73: echo "<th>".$day."</th>\n";
74: }
75: for ($count=0; $count < ($*7); $count++) {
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
89: $mysql = mysql_connect("localhost", "testuser", "somepass", "testDB");
90: $chkHEvent_sql = "SELECT event_title FROM calendar_events WHERE
91: month(event_start) = ".$month." AND
92: dayofmonth(event_start) = ".$dayArray["mday"]."
93: AND year(event_start) = ".$year." ORDER BY event_start";
94: $chkHEvent_res = mysql_query($mysql, $chkHEvent_sql)
95: or die(mysql_error($mysql));
96: if (mysql_num_rows($chkHEvent_res) > 0) {
97: while ($sev = mysql_fetch_array($chkHEvent_res)) {
98: $event_title .= stripslashes($sev["event_title"])."<br>";
99: }
100: } else {
101: $event_title = "";
102: }
103: echo "<td><a href="javascript:eventWindow('event.php?m=".$month.
104: "&amp;d=".$dayArray["mday"]."&amp;y=".$year.")">".$dayArray["mday"]."</a>
105: <br>".$event_title."</td>\n";
106: unset($event_title);
107: $start += ADAY;
108: }
109: }
110: }
```