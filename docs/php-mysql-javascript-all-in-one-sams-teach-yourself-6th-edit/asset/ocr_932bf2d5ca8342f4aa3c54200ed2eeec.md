This script includes the following components:

+   - A global variable, t, is defined. This stores a pointer to the timeout used later in the script.
+   - The startSearch() function is called when the user presses a key. This function uses setTimeout() to call the liveSearch() function after a 200-millisecond delay. The delay is necessary so that the key the user types has time to appear in the search field.
+   - The liveSearch() function assembles a filename that combines search.php with the query in the search field and then launches an AJAX request using the library's ajaxRequest() function.
+   - The displayResults() function is called when the AJAX request is complete. It deletes the bulleted list from the <div id="results"> section and then assembles a new list using the W3C DOM and the AJAX results. If there are no results, it displays a "No results" message in the list.
+   - The final lines of the script set up the startSearch() function as an event handler for the keydown event of the search field.

# Making It All Work

To try this example, you'll need three files on a web server: ajax.js (the library), search.js (the search script), and the HTML file. Figure 11.2 shows this example in action.

![](bbox=[0.08, 0.57, 0.66, 0.85])

FIGURE 11.2 The live search example as displayed in the browser.