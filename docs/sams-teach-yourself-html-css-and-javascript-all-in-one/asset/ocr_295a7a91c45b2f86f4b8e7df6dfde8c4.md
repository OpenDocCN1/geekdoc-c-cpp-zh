# LISTING 24.7 Continued

```
// make a new list
ul = document.createElement("ul");
ul.id = "list";
names = ajaxreq.responseXML.getElementsByTagName("name");
for (i = 0; i < names.length; i++) {
    li = document.createElement("li");
    name = names[i].firstChild.nodeValue;
    text = document.createTextNode(name);
    li.appendChild(text);
    ul.appendChild(li);
}
if (names.length==0) {
    li = document.createElement("li");
    li.appendChild(document.createTextNode("No results"));
    ul.appendChild(li);
}
// display the new list
div.appendChild(ul);
}
// set event handler
obj.getElementById("searchlive");
obj.onkeydown = StartSearch;
```

This script includes the following components:

+   - A global variable, t, is defined. This will store a pointer to the timeout used later in the script.
+   - The StartSearch() function is called when the user presses a key. This function uses setTimeout() to call the LiveSearch() function after a 200-millisecond delay. The delay is necessary so that the key the user types has time to appear in the search field.
+   - The LiveSearch() function assembles a filename that combines search.php with the query in the search field and launches an AJAX request using the library's ajaxRequest() function.
+   - The DisplayResults() function is called when the AJAX request is complete. It deletes a bulleted list from the <div id="results"> section, and then assembles a new list using the W3C DOM and the AJAX results. If there were no results, it displays a "No results" message in the list.
+   - The final lines of the script set the StartSearch() function up as an event handler for the onkeydown event of the search field.