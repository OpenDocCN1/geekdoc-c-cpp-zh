When a separate script file is given, script's body is ignored. Don't bother doing this:

```
```html
<script type="text/javascript" src="messageUtilities.js">
    var displayHelp = function() {
        alert("Please visit our support website.");
    };
</script>
```
```

In this case, the code in messageUtilities.js is downloaded and executed, but the code defining the displayHelp function is ignored, so displayHelp is never defined. Just break this up into separate script tags—you can include as many script tags as you like, of either type, within an HTML file. The browser treats all of those tags as if they were one big script whose code is executed in the order in which the tags appear.

These JavaScript inclusion mechanisms contribute to an overall JavaScript environment within which all subsequent scripts then run. Thus the typical JavaScript content of a dynamic HTML site, whether included directly in the HTML or loaded from separate files, consists mainly of function and variable definitions. As a page is loaded and rendered by the browser, these functions and variables cumulatively become available for access. When page loading finishes, user activity within that page triggers events that call those defined functions or access those variables as needed.

The built-up JavaScript environment remains valid until the next web page is loaded, either by the user clicking on a link or a reload of the same web page. Thus the displayMessage function defined in the earlier examples will exist for as long as the web browser stays on the page that defined it. If the browser loads a new page, that function goes away. If the browser reloads the page, then displayMessage remains available, but what really happened behind the scenes was that the “old” displayMessage function was discarded, and the page's script tag(s) defined it once more.

The built-up JavaScript environment remains valid until the next web page is loaded, either by the user clicking on a link or a reload of the same web page. Thus the displayMessage function defined in the earlier examples will exist for as long as the web browser stays on the page that defined it. If the browser loads a new page, that function goes away. If the browser reloads the page, then displayMessage remains available, but what really happened behind the scenes was that the “old” displayMessage function was discarded, and the page's script tag(s) defined it once more.

# 5.2.5 Other Related Built-In Objects

In addition to `document`, which is a JavaScript object representation of a web page's content and structure, other web browser-related JavaScript objects are available. We just list them here and leave full details to materials outside of this book:

+   - `window` The window in which a web page is being displayed.
+   - `navigator` The web browser application itself.
+   - `screen` The user's display screen.