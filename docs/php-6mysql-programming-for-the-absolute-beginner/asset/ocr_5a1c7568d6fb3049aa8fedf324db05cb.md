```
date_default_timezone_set("AMERICA/INDIANA/INDIANAPOLIS");
$today = date("F j, Y, g:i a");

//print "Date: $today<br>\n";
$location = getenv("REMOTE_ADDR");
//print "Location: $location<br>\n";

//add results to log file
$lgfp = fopen($logFile, "a");
$logLine = $student . "\t";
$logLine .= $today . "\t";
$logLine .= $location . "\t";
$logLine .= $numCorrect . "\t";
$logLine .= $percentage . "\n";

fputs($lgfp, $logLine);
fclose($lgfp);
```

```
?>
</body>
</html>
```

I add a few more elements to the log file that might be useful to a test administrator. Of course, I add the student's name and current date. I also added a location variable, which uses the $REMOTE_ADDR environment variable to indicate which machine the user was on when she submitted the exam. This can be useful because it can alert you to certain kinds of hacking. (A person taking the same quiz several times on the same machine but with a different name, for example.)

I also indicated the current time. Time manipulation is a little more complex in PHP 6 than it was in previous versions, but it is very powerful.

```
date_default_timezone_set("AMERICA/INDIANA/INDIANAPOLIS");
$today = date("F j, Y, g:i a");
```

The grade quiz program adds the number correct and the percentage to the log file as well, then closes the file.

Notice that the data in the log file is delimited with tab characters. This is done so an analysis program could easily work with the file using the split command. Also, most spreadsheet programs can read a tab-delimited file, so the log file is easily imported into a spreadsheet for further analysis.