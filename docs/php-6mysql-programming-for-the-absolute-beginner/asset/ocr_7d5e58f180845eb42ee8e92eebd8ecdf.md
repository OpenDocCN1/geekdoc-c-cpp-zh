```
$logFile = ".log";
if ($password == "absolute"){
$lines = file($logFile);
print "<pre>\n";
foreach ($lines as $theline){
print $theline;
} // end foreach
print "</pre>\n";
} else {
print "<HERE
<p class = "error">
Incorrect Password.<br />
You must have a password in order to view this log.
</p>
HERE;
} // end if
?>
</body>
</html>
```

Improve this program by writing the data into an HTML table. However, not all spreadsheets can easily work with HTML table data, so I prefer the tab format. It isn't difficult to add data analysis to the log viewer, including mean scores, standard deviation, and suggested curve values.

# SUMMARY

This chapter explored the use of sequential files as a data storage and retrieval mechanism. You learned how to open files in read, write, and append modes and you know how file pointers refer to a file. You wrote data to a file and loaded data from a file with appropriate functions. You learned how to load an entire file into an array. You can examine a directory and determine which files are in the directory. You learned how to use basic regular expressions in the preg_grep() function to display a subset of files in the directory. Finally, you put all this together in a multi-program system that allows multiple levels of access to an interesting data set. You should be proud.