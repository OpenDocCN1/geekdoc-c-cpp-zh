TRY IT YOURSELF
Making a Live Search Form
continued

NOTE
If you want to learn more about PHP try Sams Teach Yourself PHP: MySQL and Apache All-in-One (ISBN: 0672329976X).

This chapter is too small to teach you PHP; but here's a summary of how this program works:

+   - The header statement sends a header indicating that the output is in XML format. This is required for XMLHttpRequest to correctly use the responseXML property.
+   - The $names array stores the list of names. You can use a much longer list of names without changing the rest of the code.
+   - The program looks for a GET variable called query and uses a loop to output all the names that match the query.
+   - Because PHP can be embedded in an HTML file, the <?php and ?> tags indicate that the code between them should be interpreted as PHP.

Save the PHP program as search.php in the same folder as the HTML file. You can test it by typing a query such as search.php?query=john in the browser's URL field. Use the View Source command to view the XML result.

# The JavaScript Front End

Finally, the JavaScript for this example is shown in Listing 24.7.

```
LISTING 24.7 The JavaScript File for the Live Search Example
// global variable to manage the timeout
var t;
// Start a timeout with each keypress
function StartSearch() {
  if (window.clearTimeout(t);
  t = window.setTimeout("LiveSearch()",200);
}
// Perform the search
function LiveSearch() {
// assemble the PHP filename
query = document.getElementById("searchlive").value;
filename = "search.php?query=" + query;
// DisplayResults will handle the Ajax response
ajaxCallback = DisplayResults;
// Send the Ajax request
ajaxRequest(filename);
}
// Display search results
function DisplayResults() {
// remove old list
ul = document.getElementById("list");
div = document.getElementById("results");
div.removeChild(ul);
```