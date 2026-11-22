# LISTING 11.6 The PHP Code for the Live Search Example

```
<?php
header("Content-type: text/xml");
$names = array (
"John Smith", "Jane Smith", "Jane Tillman",
"Abraham Lincoln", "Sally Johnson", "Kilgore Trout",
"Bob Atkinson", "Joe Cool", "Dorothy Barnes",
"Elizabeth Carlson", "Frank Dixon", "Gertrude East",
"Harvey Frank", "Ingo Montoya", "Jeff Austin",
"Lynn Killington", "Michael Washington", "Nancy West" );
echo "<?xml version=\"1.0\" ?>\n";
echo "<names>\n";
while ( list($k,$v)=each($names)) {
if (stristr($v,$_GET['query'])) {
echo "<name>$v</name>\n";
}
}
echo "</names>\n";
?>
```

You've seen PHP scripts before but haven't gone full steam ahead with PHP (that's up next), so here's a summary of how this program works:

+   * The header statement sends a header indicating that the output is in XML format. This is required for XMLHttpRequest to correctly use the responseXML property.
+   * The $names array stores the list of names. You can use a much longer list of names without changing the rest of the code.
+   * The program looks for a GET variable called query and uses a loop to output all the names that match the query.
+   * Save the PHP script as search.php in the same folder as the HTML file. You can test it by typing a query such as search.php?query=John in the browser's URL field. Use the View Source command to view the XML result.

# The JavaScript Front End

Finally, the JavaScript for this example is shown in Listing 11.7.

# LISTING 11.7 The JavaScript File for the Live Search Example

```
// global variable to manage the timeout
var t;
// Start a timeout with each keypress
```