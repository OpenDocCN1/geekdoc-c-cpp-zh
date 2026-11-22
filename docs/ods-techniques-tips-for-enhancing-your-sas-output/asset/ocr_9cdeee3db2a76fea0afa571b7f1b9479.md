```
$.getScript(base + 'jquery.tablesorter.min.js', load);
$.getScript(base + 'jquery.tablecloth.js', load);
});
```

This might be a little bit confusing if you've never seen JavaScript or used jQuery before. The first line simply calls the inner function when the HTML document has been completely loaded by the browser. The inner function loads four JavaScript files (using $.getScript). These four JavaScript files contain the tablecloth plugin code. Since $.getScript runs asynchronously, we are using another function (load) as a callback function to $.getScript to keep track of how many of the JavaScript files have been loaded. Once all four have been loaded, we fire off the tablecloth plugin on all of the elements with class="table" (i.e., .table) on them.

When you run the ODS HTML command above with a PROC PRINT, the output looks like Figure 5.6.

# Figure 5.6: Adding JavaScript effects to your ODS HTML

![](bbox=[0.06, 0.4, 0.96, 0.65])

Notice that the look has changed somewhat from the SAS default style. Table rows are alternating colors, and the column headers are clickable so that the columns can be sorted.

# Change the Image Format Used by Graphs

By default HTML3 and HTML4 use a bitmapped graphics format called PNG for graphs. HTML5 on the other hand supports inline SVG and uses that as the default. Depending on your needs, you may want to change the default to another format. There are actually two methods for changing graph formats depending on whether you are using traditional graphs or the newer template-based statistical graphics.

For traditional graphs, you would use the GOPTIONS statement to change the graphics device. Some of the commonly used devices for HTML would be GIF, JPEG, PNG, SVG, JAVA, or ACTIVEX. To set the graphics device to GIF, you would use the following.